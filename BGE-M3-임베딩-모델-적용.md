# BGE-M3 임베딩 모델 적용

## 문제 상황
1차 모델(paraphrase-multilingual-mpnet-base-v2) 로 30개 쿼리 셋 평가를 돌린 결과, 한국어/영어 격차와 한국어 brand 매칭의 약점이 정량적으로 드러났습니다 ([RAG 파이프라인 종단 검증](RAG-파이프라인-종단-검증) 참고). 이 시점에서 다국어 retrieval 분야의 대안 후보를 비교해 보는 게 합리적이라 판단했습니다.

## 후보 비교

| 후보 | 차원 | 크기 | 비고 |
|---|---|---|---|
| paraphrase-multilingual-mpnet-base-v2 (현재) | 768 | ~470MB | 정통 SBERT, 베이스라인 |
| **BAAI/bge-m3** | 1024 | ~2.3GB | 다국어 retrieval 전용 학습 |
| intfloat/multilingual-e5-large | 1024 | ~2.2GB | 비슷한 품질, query/passage prefix 사용성 부담 |
| jhgan/ko-sroberta-multitask | 768 | ~470MB | 한국어 전용, 영어 라벨 매칭 약화 우려 |

BGE-M3 를 1순위로 잡았습니다.
- 다국어 retrieval 학습 데이터가 풍부 — 우리 한·영 혼재 인덱스에 적합
- prefix 같은 사용성 부담 없이 그대로 encode
- 차원 1024 로 표현력 더 큼

## 적용 ([#23](https://github.com/medi4me/mediforme-chatbot-rag/issues/23) / PR [#24](https://github.com/medi4me/mediforme-chatbot-rag/pull/24))
- Settings 의 embedding_model_name 을 BAAI/bge-m3 로, embedding_dimensions 를 1024 로 변경
- .env.example 도 같이 갱신
- 차원이 768 → 1024 로 바뀌어 기존 인덱스와 호환 안 됨 → 재빌드 필요. 비교용 베이스라인은 data/index_mpnet/ 으로 보존

## 적용 중 발견된 이슈 ([#25](https://github.com/medi4me/mediforme-chatbot-rag/issues/25) / PR [#26](https://github.com/medi4me/mediforme-chatbot-rag/pull/26))
첫 인덱스 빌드 시도에서 attention 단계에서 OOM 이 발생했습니다.

```
RuntimeError: Invalid buffer size: 128.00 GiB
```

원인: BGE-M3 의 default max_seq_length 가 8192. attention 행렬이 seq² 비례로 매우 커서 batch 처리 시 메모리가 폭발한 것입니다 (`batch 32 × heads 16 × 8192 × 8192 × 4 bytes ≈ 138GB`). 기존에 쓰던 mpnet 의 default 가 128 이라 안 터졌던 부분입니다.

해결: 임베더 로더에서 `model.max_seq_length = min(model.max_seq_length, 1024)` 로 캡을 씌웠습니다. 우리 청크가 토큰 환산 500~800 정도라 1024 면 정보 손실이 거의 없습니다.

## 인덱스 빌드 결과
- 청크 수: 3,168 (mpnet 과 동일 — 청커 변경 없음)
- 인덱스 파일: 12MB (mpnet 9.3MB)
- 임베딩 시간: 572초 (mpnet 25초 대비 약 22배 — 모델 크기 차이)

추론 시간이 mpnet 대비 늘어났지만 ingest 가 batch 작업이라 실서비스 latency 와 무관합니다. 검색 latency 는 별도로 작은 영향만 있습니다 (아래).

## 평가 요약
같은 30개 쿼리 셋, 같은 데이터로 두 모드(OFF / ON) 측정. 자세한 비교 표는 [모델 비교 — mpnet vs BGE-M3](모델-비교-mpnet-vs-BGE-M3) 페이지를 참고하세요.

요약:
- **영어 검색 품질이 크게 향상**: Recall@10 0.733 → 0.867, MRR 0.520 → 0.744
- **한국어 검색은 미세 후퇴**: Recall@10 0.533 → 0.467
- **전체 평균은 향상**: Recall@10 0.633 → 0.667, MRR 0.385 → 0.470
- Latency p50: 18.4ms → 22.8ms (소폭 증가)

## 한계와 다음 작업
- 영어 라벨에 대한 의미 매칭 능력이 분명히 강화됐고, 영어 카테고리 점수에 직접 반영됐습니다.
- 다만 한국어 brand 명("타이레놀", "게보린") 과 영어로 쓰여 있는 청크 본문 사이의 cross-lingual 매칭은 BGE-M3 도 풀어내지 못했습니다. 모델만의 문제가 아니라 인덱스 메타에 한·영 정규화 정보가 함께 들어가야 풀릴 영역으로 보입니다.
- 다음 단계: 청크 메타에 한·영 brand 동의어 prepend / drug_id 매칭에 alias 룰 추가 / 같은 쿼리 셋으로 추가 회귀 측정.
