# 논문 추천 — 2026-12-10

> 이 추천은 자동 선별 결과이며 **의사의 검토가 필요합니다.**

- **연구 날짜**: 2026-12-10 (Asia/Seoul 기준 어제)
- **실제 검색 기간**: 2026-11-11 ~ 2026-12-10 (1일 → 7일 → 30일로 확장)
- **검색 쿼리**: `chest radiograph deep learning` (30일 창에서는 보조로 `chest X-ray`도 사용)
- 일부 저널 검색이 HTTP 429(요청 제한)로 누락되었을 수 있습니다.
- 1일·7일 창에는 흉부 X선과 무관한 논문(뇌종양 reader study, 의료 AI 로그 논평)만 있었습니다. 30일 창에서 `recommended/`에 이미 있거나 무관한 논문(유방 촬영 파운데이션 모델, 손 X선, 골절 CT, 순서형 등급 분류, 결측 모달리티 학습 등)을 제외하니 2편만 남았습니다. 3편을 채우기 위해 관련성 기준을 낮추지 않았습니다.

## 코호트 요약 (집계 수치만)

- 마스킹된 `llm.hospital` 뷰: 272건의 흉부 X선 (고유 환자 153명)
- 정상 소견 145건(약 53%), 이상 소견 127건(Infiltration, Atelectasis, Effusion, Nodule 등, 복수 소견 포함)
- 촬영 자세: PA 184건, AP 88건
- 연령 9~87세, 5개 기관 코드(INST01~05), 합성 데이터

## 선정 논문

두 논문 모두 방법론 연구이며 환자 코호트 임상 결과는 없어 임상적 우선순위는 낮습니다.

### RadXAI: Evidence-Grounded and Verifiable Reasoning for Medical VLMs Using Radiology Data (NeurIPS, 2026-12-09)

- 링크: http://arxiv.org/abs/2612.14150v2
- **축**: 환각 억제, 근거 기반 판독문 생성
- **왜 관련 있는가**: 흉부 X선 VQA/판독문 생성에서 시각 검색 증강으로 환각률을 45.1%→15.6%로 줄였다고 보고합니다.
- **우리 데이터의 근거**: 영상-판독문 쌍 272건, 정상 53%/이상 47%로 환각 평가 구성이 가능합니다.
- **알 수 없는 것**: 대규모 공개 데이터 결과이며 소규모 합성 코호트로 재현·검증은 불가합니다. reader study가 아닙니다.

### Clinically admissible counterfactual decoding for hallucination-robust medical vision–language models (Medical Image Analysis, 2026-12-05)

- 링크: https://doi.org/10.1016/j.media.2026.104411
- **축**: 환각 억제
- **왜 관련 있는가**: 의료 VLM의 환각 대응 방법으로, 판독문 생성 평가 관점에서 위 논문과 비교할 만합니다.
- **우리 데이터의 근거**: 영상-판독문 쌍과 이상 소견 약 47%.
- **알 수 없는 것**: 초록이 제공되지 않아 제목 기준의 잠정 판단이며, 효과와 임상 검증 여부는 확인할 수 없습니다.
