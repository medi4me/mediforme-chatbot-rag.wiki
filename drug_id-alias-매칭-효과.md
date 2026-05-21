# drug_id 필터 brand·generic alias 매칭 효과

[청크 헤더 prepend 효과](청크-헤더-prepend-효과) 와 [평가셋 80 확장 결과](평가셋-80-확장-결과) 두 페이지 모두 "OFF 모드는 회복됐지만 ON 모드(drug_id 필터)는 여전히 0.125 수준이고, RetrievalService 의 drug_id 매칭에 alias 룰 추가가 별도로 필요하다"로 끝났습니다. 이 페이지는 그 보강 작업과 측정 결과입니다.

## 배경 / 가설

- drug_id 필터는 `chunk.drug_name` 한 필드만 substring 매칭하고 있었습니다.
- FDA 청크는 drug_name 이 brand 명("Pain Reliever Extra Strength")인 반면 사용자 drug_id 는 generic("acetaminophen")인 경우가 많아, ON 모드에서 매칭이 거의 실패했습니다.
- 청크에 brand·generic 메타를 함께 보존하고 세 필드에 OR 매칭하면 ON 점수가 OFF 수준까지 따라올 것이라는 가설입니다.

## 변경 ([#33](https://github.com/medi4me/mediforme-chatbot-rag/issues/33) / PR [#34](https://github.com/medi4me/mediforme-chatbot-rag/pull/34))

- Chunk 모델에 `brand_name` / `generic_name` 필드 추가 (optional, default `""`)
- chunker 가 label 의 brand·generic 을 청크로 propagate
- `_matches_filters` 가 drug_id 를 `drug_name` / `brand_name` / `generic_name` 세 필드에 OR substring 매칭 — 셋 중 하나라도 걸리면 통과

### 인덱스 반영

- 이번 변경은 메타 필드만 추가하고 청크 text 는 바꾸지 않습니다. 약 이름 헤더(`[brand / generic]`)는 [청크 헤더 prepend](청크-헤더-prepend-효과) 단계에서 이미 text 에 들어가 있습니다.
- 그래서 풀 재인제스트 대신 기존 인덱스의 `chunks.json` 헤더를 파싱해 brand·generic 메타만 백필했습니다. text 가 불변이라 `index.faiss` 벡터는 그대로 재사용했고 재임베딩은 하지 않았습니다.
- 필터가 세 필드 OR 매칭이라, 헤더의 이름 집합을 그대로 채우면 정식 재빌드와 동작이 동일합니다.
- 백필 스크립트: `scripts/backfill_chunk_aliases.py` (일회성 마이그레이션, 향후 정식 재빌드는 ingest CLI 가 올바른 메타를 생성)

## 측정 — 시드 620 · BGE-M3 · 헤더 · 평가셋 80, alias 적용 전후

### ON 모드 (drug_id 필터) — 언어별

| 분할 | N | 적용 전 R@10 | 적용 후 R@10 | 적용 전 MRR | 적용 후 MRR |
|---|---|---|---|---|---|
| en | 37 | 0.216 | **0.784** | 0.216 | **0.784** |
| ko | 43 | 0.047 | **0.488** | 0.047 | **0.488** |
| 전체 | 80 | 0.125 | **0.625** | 0.125 | **0.625** |

### ON 모드 — 카테고리별 R@10

| 카테고리 | N | 적용 전 | 적용 후 |
|---|---|---|---|
| pain | 13 | 0.077 | **0.846** |
| kor_otc | 7 | 0.000 | **1.000** |
| anticoagulant | 4 | 0.000 | **0.750** |
| gi | 6 | 0.333 | **0.667** |
| antibiotic | 3 | 0.333 | **0.667** |
| oncology | 10 | 0.100 | **0.600** |
| biologics | 5 | 0.000 | **0.600** |
| psych | 7 | 0.286 | **0.571** |
| allergy | 4 | 0.000 | **0.500** |
| antiviral | 5 | 0.000 | **0.400** |
| hormone | 3 | 0.000 | **0.333** |
| chronic | 10 | 0.000 | **0.200** |
| new | 3 | 1.000 | 1.000 |

### OFF 모드 (불변 — 정상성 확인)

| 분할 | N | R@10 | MRR |
|---|---|---|---|
| 전체 | 80 | 0.600 | 0.577 |

- OFF 모드 수치가 적용 전과 동일합니다. 메타만 백필하고 벡터를 그대로 재사용했으므로 자유 검색 품질은 그대로 보존됐다는 확인입니다.

### Latency (ON, 검색 단일 호출)
- p50 18.4 ms / p95 46.8 ms

## 분석

**가설이 검증됐습니다.**
- ON 모드 전체 R@10 0.125 → 0.625 (5배). 거의 모든 카테고리가 함께 올랐습니다.
- pain 0.077 → 0.846, kor_otc 0.000 → 1.000 처럼 brand·generic 이 갈리던 카테고리에서 회복 폭이 큽니다. drug_id 가 generic 인데 청크 drug_name 이 brand 라 떨어지던 케이스가 정확히 풀린 모습입니다.
- ON(0.625)이 OFF(0.600)를 살짝 넘습니다. 필터가 올바른 약으로 후보를 좁히면서, 자유 검색에서 다른 약 청크에 묻히던 정답이 살아난 결과입니다.

**남는 실패는 대부분 cross-lingual 검색 단계의 한계입니다.**
- 노바스크·리피토·자누비아 같은 한국 처방 brand 쿼리는 drug_id(generic) 필터가 정확해도 top-50 후보 안에 해당 약 청크가 semantic 으로 안 떠서 빈 결과가 됩니다. 필터가 아니라 검색 자체의 한계입니다.
- 한국 brand("타이레놀") ↔ 영어 generic("acetaminophen") 매핑은 alias 사전이 필요하며 Phase 2 별도 작업으로 다룹니다.

## 정리
- **ON 모드 R@10 0.125 → 0.625** — drug_id 정규화의 첫 보강으로 ON 모드가 OFF 수준까지 회복.
- 세 필드 OR 매칭만으로 brand↔generic cross-name 케이스가 대부분 해결됐습니다.
- 남은 약점은 한국 brand → 영어 generic cross-lingual 매핑으로, Phase 2 에서 alias 사전으로 다룹니다.
