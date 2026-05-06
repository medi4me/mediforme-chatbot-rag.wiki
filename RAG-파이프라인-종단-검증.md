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

## 2차 정량 평가 — 분할 + 필터 비교

1차 평가에서 한국어/영어 점수 차이는 확인됐지만, 어느 영역에서 어떤 식으로 무너지는지 더 구체적으로 파악하는 게 우선이라 판단했습니다. 평가 러너에 카테고리·난이도 분할, drug_id 필터 ON/OFF 비교, 실패 케이스 자동 추출을 추가해([#21](https://github.com/medi4me/mediforme-chatbot-rag/issues/21) / PR [#22](https://github.com/medi4me/mediforme-chatbot-rag/pull/22)) 같은 30개 쿼리로 두 모드를 측정했습니다.

### 언어별 — OFF vs ON 비교

| 분할 | N | OFF Recall@10 | ON Recall@10 | OFF MRR | ON MRR |
|---|---|---|---|---|---|
| en | 15 | **0.733** | 0.333 | **0.520** | 0.283 |
| ko | 15 | 0.533 | 0.400 | 0.250 | 0.211 |
| **전체** | 30 | **0.633** | 0.367 | **0.385** | 0.247 |

ON 모드(drug_id 필터 적용) 가 OFF 보다 점수가 더 떨어진다는 다소 의외의 결과가 나왔습니다. 한 가지 원인이 아니라 두 가지 문제가 겹쳐 있는 것으로 보입니다.

### 두 가지 다른 문제가 겹쳐 있음

**(1) drug_id 매칭 룰이 substring 한정 — 정규화 부족**

- 영문 generic 명("acetaminophen") 으로 필터를 걸면 chunk.drug_name 에 그 substring 이 있는 청크만 통과합니다. 그런데 실제 인덱스의 acetaminophen 관련 청크는 brand 명("Pain Reliever Extra Strength" 등) 으로 저장돼 있어 매칭이 안 됩니다.
- 영어 카테고리에서 ON 모드 점수가 크게 떨어진 주된 원인입니다.
- 해결 방향: 청크 메타에 brand·generic 동의어를 추가하거나, RetrievalService 의 drug_id 매칭에 alias 룰을 추가.

**(2) 한국어 brand 쿼리는 의미 매칭 단계부터 실패**

- "타이레놀 먹으면 안 되는 사람" 으로 검색했을 때 oversample 후보 50개 중 "타이레놀" drug_name 청크가 한 개도 없는 케이스가 다수입니다. drug_id 필터를 거는 단계에 도달하기도 전에 이미 의미 매칭에서 후보가 빠진 상태라 ON 모드로도 회복 불가.
- 1차 평가에서 정성 관찰로 봤던 "한국어 brand name 매칭 약함" 이 분할 분석으로 더 분명해졌습니다.
- 해결 방향: 임베딩 단의 다국어 매칭 능력 개선이 필요합니다. 인덱스 청크에 한·영 brand 명을 같이 넣어 매칭 표면적을 늘리거나, 다국어 임베딩 모델 후보 비교 검토가 같이 갑니다.

### 카테고리별 (OFF 기준)

| 카테고리 | N | Recall@10 | MRR |
|---|---|---|---|
| anticoagulant | 1 | 1.000 | 1.000 |
| psych | 2 | 1.000 | 0.350 |
| pain | 7 | 0.714 | 0.476 |
| new | 3 | 0.667 | 0.667 |
| chronic | 5 | 0.600 | 0.262 |
| gi | 4 | 0.500 | 0.375 |
| allergy | 4 | 0.500 | 0.312 |
| kor_otc | 2 | 0.500 | 0.125 |
| antibiotic | 2 | 0.500 | 0.100 |

`kor_otc` (게보린·판콜에이) 의 MRR 이 가장 낮습니다 — 한국 brand 약점이 카테고리 분할에서도 일관되게 보입니다.

### Latency
- OFF: p50 18.4ms / p95 47.4ms
- ON: p50 19.0ms / p95 52.8ms

필터 후처리(파이썬 리스트 컴프리헨션) 의 추가 비용은 거의 없습니다.

### 정리
- **점수 격차의 1차 원인은 정규화·매칭 룰** (drug_id 매칭이 substring 한정) 이라 메타·룰 보강으로 회복 여지가 큽니다.
- **두 번째 원인은 의미 매칭 단계** 의 한국어 brand 한계로, 임베딩 단의 보완이 별도로 필요합니다.
- 두 갈래를 차례로 적용하면서 같은 쿼리 셋으로 회귀를 측정해 나가려고 합니다.

## 다음 단계
- **MFDS 시드 정제** — 식약처 등재명에 정확히 매칭되도록 7개 항목 갱신
- **backend_medi 통합** — HttpRagClient + ChatbotRagClient 포트 작업 (다른 레포)
- **인덱스 메타·매칭 룰 보강** — drug_id 정규화 alias / 청크 brand-generic 동의어 추가
- **임베딩 모델 후보 비교** — 같은 쿼리 셋으로 회귀 측정
