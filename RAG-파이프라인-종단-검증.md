# RAG 파이프라인 종단 검증

## 문제 상황

### 문제 인식
RAG 서비스의 페처(FDA / MFDS) · 청커 · 임베더 · FAISS · /retrieve 까지 컴포넌트는 모두 갖춰졌습니다. 다만 이걸 한 번에 묶어 실제로 데이터를 인덱스에 넣어본 적이 없어서, 다음 단계인 backend_medi 통합으로 넘어가도 빈 인덱스만 받는 상황이었습니다.

### 문제 정의
end-to-end 파이프라인이 실제로 동작하는지, 그리고 검색이 한국어·영어 쿼리에 의미 있는 결과를 내는지 한 번에 확인하려 했습니다. 통합 직전에 빈 인덱스 위험을 차단하는 것이 1차 목표였습니다.

## 문제 해결 과정

### 1. 키와 환경 준비
MFDS API 키는 backend_medi 가 이미 쓰고 있는 공공데이터포털 키를 공유하기로 결정했습니다. 정석은 서비스마다 분리지만, RAG 의 ingest 호출량은 일회성·소량이라 backend_medi 의 검색 호출 쿼터에 영향이 거의 없을 것으로 봤습니다. OPENFDA_API_KEY 는 일단 발급 없이 진행하기로 했습니다 (분당 240회 / 일 1000회 제한에 걸리면 그때 받기로).

### 2. 1차 스모크 테스트 → MFDS 404 발견
처음 시도에서 FDA 의 tylenol 은 13 chunks 정상 수집됐지만, MFDS 의 타이레놀은 404. 처음 페처를 만들 때 식약처 공공데이터포털의 endpoint 를 추측으로 잡았던 게 원인이었습니다.

```
https://apis.data.go.kr/1471000/DrugPrdtPrmsnInfoService06/getDrugPrdtPermitDtlInq03 → 404
```

### 3. backend_medi 코드 분석으로 정답 확인
backend_medi 의 MFDS 관련 파일들을 읽어 정확한 endpoint 를 확인했습니다.

- `MfdsApiConfig.java` — `api.mfds.service-url` 설정 키
- `application.yml` — `service-url: https://apis.data.go.kr/1471000/DrbEasyDrugInfoService`
- `MfdsMedicineClient.java` 의 `buildUrl()` 메서드

→ base URL 은 `DrbEasyDrugInfoService` (e약은요 정통 서비스) 가 맞았습니다.

### 4. 수정 후 호출 → 이번엔 500
base URL 만 갈아끼우고 다시 호출하니 500 이 떨어졌습니다.

```
https://apis.data.go.kr/1471000/DrbEasyDrugInfoService?serviceKey=...&itemName=타이레놀
→ 500 Internal Server Error: Unexpected errors
```

backend_medi 의 `buildUrl()` 은 service URL 뒤에 곧장 `?serviceKey=...` 를 붙이는 방식인데, 실제로 그 URL 을 그대로 보내면 500 이 나는 것을 확인했습니다. backend_medi 쪽 클라이언트도 잘못 호출하고 있는 정황입니다.

### 5. 표준 operation 명시 → 정상 응답
e약은요 정통 operation `getDrbEasyDrugList` 를 명시적으로 붙여 호출하니 정상 응답이 왔습니다.

```
https://apis.data.go.kr/1471000/DrbEasyDrugInfoService/getDrbEasyDrugList?serviceKey=...&itemName=타이레놀
→ 200 OK, items 7건
```

backend_medi 의 잘못된 호출 패턴을 따라가지 않고 표준 endpoint 로 가는 것이 안전하다고 판단했습니다. 이 수정은 fix 이슈([#17](https://github.com/medi4me/mediforme-chatbot-rag/issues/17) / PR [#18](https://github.com/medi4me/mediforme-chatbot-rag/pull/18)) 로 정리해 머지했습니다.

### 6. 본 ingest 실행
시드 파일 두 개로 일괄 실행:

```bash
uv run python -m mediforme_chatbot_rag.ingestion.run \
  --fda-drugs-file data/seed_fda.txt \
  --mfds-drugs-file data/seed_mfds.txt
```

- FDA 51개 / MFDS 31개 = 총 82개 약 fetch
- FDA 51/51 성공, MFDS 24/31 성공 (등재명 매칭 안 된 7개 실패: 이지엔식스 / 컨택600 / 잔탁 / 박카스 / 인사돌 / 인공눈물 / 센트룸)
- 청크 누적 후 일괄 임베딩 25.3초 → FaissIndex 저장

### 7. /retrieve 동작 확인
서버를 띄우고 한국어/영어 쿼리 각각 한 개씩 검증했습니다.

**한국어 쿼리** "타이레놀 먹으면 안 되는 사람" (top 3):

| 순위 | drug_name | section | similarity |
|---|---|---|---|
| 1 | 지르텍정 | 상호작용 | 0.77 |
| 2 | 게보린정 | 상호작용 | 0.67 |
| 3 | 어린이타이레놀산 | 상호작용 | 0.66 |

**영어 쿼리** "acetaminophen liver damage warning" (top 3):

| 순위 | drug_name | section | similarity |
|---|---|---|---|
| 1 | Pain Reliever Extra Strength | warnings | 0.85 |
| 2 | Daytime Cold and Flu | warnings | 0.80 |
| 3 | Atorvastatin calcium | contraindications | 0.63 |

## 문제 해결 성과

### 인덱스 통계
- 총 청크: **3,168**
  - FDA 51 약물 → 약 2,820 chunks (다인 약: wegovy 162, duloxetine 121, tramadol 119, sertraline 111)
  - MFDS 24 약물 → 약 107 chunks (e약은요 섹션 최대 7개 중 텍스트 있는 것만)
- 인덱스 파일: **14.8MB**
  - `data/index/index.faiss` 9.3MB
  - `data/index/chunks.json` 5.5MB
- 임베딩 시간: **25.3초** (CPU, 모델 캐시 후)

### 검색 품질 (정성 관찰)
- **영어 매칭 강함** — 직접 매칭 쿼리에서 0.85 의 high similarity 로 의미상 정확한 청크가 1순위
- **한국어 brand name 매칭 약함** — "타이레놀" 자체가 1순위에 안 옴. SBERT 다국어 모델이 brand name token 보다 일반 의미 매칭을 더 잘 잡는 구조적 한계
- 이 약점은 backend_medi 가 `/retrieve` 호출 시 `drug_id` 필터를 같이 넘기는 패턴으로 보완 가능 (인텐트 추출은 backend_medi 책임 영역)
- FDA + MFDS 청크가 한 인덱스 안에 혼재해도 정상 동작, source 필드로 후속 분기 가능

### 부수 산출물
- **fix(ingestion): MFDS endpoint 수정** ([#17](https://github.com/medi4me/mediforme-chatbot-rag/issues/17) / PR [#18](https://github.com/medi4me/mediforme-chatbot-rag/pull/18)) — 이번 검증 과정에서 발견·수정
- **backend_medi 의 MfdsMedicineClient buildUrl() 도 같은 버그 가능성** — 별도 레포 수정 필요 정황

## 1차 정량 평가 결과

평가 프레임워크([#19](https://github.com/medi4me/mediforme-chatbot-rag/issues/19) / PR [#20](https://github.com/medi4me/mediforme-chatbot-rag/pull/20)) 를 붙여 손으로 만든 30개 쿼리(한국어 15 / 영어 15) 로 첫 측정을 진행했습니다.

### 측정 결과

| 분할 | N | Recall@5 | Recall@10 | MRR |
|---|---|---|---|---|
| en | 15 | 0.667 | 0.733 | 0.520 |
| ko | 15 | 0.467 | 0.533 | 0.250 |
| **전체** | 30 | 0.567 | 0.633 | 0.385 |

**Latency** (검색 단일 호출, 모델 사전 로드): p50 11.2ms / p95 400.7ms

### 해석
- **한국어/영어 격차가 뚜렷합니다.** Recall@10 에서 약 20%p, MRR 에서 약 2배 차이가 납니다. 정성 관찰 단계에서 보였던 "한국어 brand name 매칭이 약하다" 는 직관이 숫자로 확인됐습니다.
- **위고비/오젬픽 같은 영어 brand 약은 한국어 검색에서 잘 안 잡힙니다.** "위고비 부작용" 같은 쿼리에서 top-5 안에 위고비 청크가 들어오지 않는 현상을 확인했습니다 (인덱스에는 162개 청크가 있음에도). SBERT 다국어 모델이 한국어 brand 토큰과 영어 brand 토큰을 같은 의미로 매핑하지 못하는 구조적 한계입니다.
- **운영 보완**: backend_medi 가 사용자 질의에서 약 이름을 인식해 generic / 영문 brand 로 정규화한 뒤 `/retrieve` 의 `drug_id` 필터로 넘기는 패턴이 가장 정석입니다. 이름 정규화는 backend_medi 의 RxNormMedicineSearchAdapter 책임 영역과 정합적입니다.
- **Latency** 는 평균 11ms 로 충분히 빠르나 p95 가 400ms 로 튑니다. 표본이 30개라 일부 outlier 의 영향이 큽니다. 표본을 늘리거나 워밍업을 강화하면 안정될 것으로 보입니다.

### 다음 측정 사이클에서 보고 싶은 것
- 한국어 brand 정규화를 backend_medi 통합 후에 적용했을 때의 한국어 점수 변화
- 모델 교체(BGE-M3 등) 시 한국어 점수 회복 가능성
- 표본을 50~80개로 늘렸을 때 카테고리별 점수 분포

## 다음 단계
- **MFDS 시드 정제** — 식약처 등재명에 정확히 매칭되도록 7개 항목 갱신
- **backend_medi 통합** — HttpRagClient + ChatbotRagClient 포트 작업 (다른 레포)
- **모델·청킹 전략 비교 실험** — 1차 평가 점수를 베이스라인으로 두고 BGE-M3 등 후보 모델 교체 시 점수 변동 측정
