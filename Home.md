# mediforme-chatbot-rag wiki

Mediforme Chatbot RAG Service 의 설계·검증 로그입니다.

## 검증·평가
- [RAG 파이프라인 종단 검증](RAG-파이프라인-종단-검증) — Phase C-2 ingest CLI 와 /retrieve 의 end-to-end 동작 검증, MFDS endpoint 디버깅, 1차/2차 정량 평가
- [BGE-M3 임베딩 모델 적용](BGE-M3-임베딩-모델-적용) — 다국어 임베딩 후보 비교 후 BGE-M3 도입, OOM 디버깅, 적용 결과
- [모델 비교 — mpnet vs BGE-M3](모델-비교-mpnet-vs-BGE-M3) — 같은 쿼리 셋으로 두 모델 점수·Latency·인덱스 비용 한 자리 비교
- [청크 헤더 prepend 효과](청크-헤더-prepend-효과) — 청크 텍스트에 약 이름 헤더 prepend 했을 때 한국어 매칭 회복 효과 측정
- [시드 확장 효과 (~620종)](시드-확장-효과) — 시드 80 → 620 확장 후 평가셋 30으로 측정한 한계
- [평가셋 80 확장 결과](평가셋-80-확장-결과) — 평가셋 30 → 80 확장으로 시드 확장의 진짜 가치 측정. 새 카테고리(항암·biologics·항바이러스) 회복 확인
- [drug_id 필터 alias 매칭 효과](drug_id-alias-매칭-효과) — drug_id 필터에 brand·generic OR 매칭 추가. ON 모드 R@10 0.125 → 0.625 회복
- [RAG 구성 종합 비교 (ablation)](RAG-구성-종합-비교) — 모델·헤더·시드·필터를 시드620·80쿼리 한 조건에서 통일 측정. 채택 구성(BGE-M3+헤더+시드620+alias) 정당화

## 외부 링크
- [백엔드 위키 5.6 — Chatbot RAG 도입 설계 (Phase B)](https://github.com/medi4me/backend_medi/wiki/5.6-기술-의사결정-(Decisions)-‐-Chatbot-RAG-도입-설계)
- [측정 기반 근거 — A vs B 베이스라인 리포트 (PR #59)](https://github.com/medi4me/backend_medi/pull/59)
