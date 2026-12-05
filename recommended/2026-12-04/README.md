# 2026-12-04 논문 추천

> **의사 검토 필수**: 아래 추천은 자동 선별 결과이며 임상 적용 전 의사의 검토가 필요합니다.

- 연구 날짜: 2026-12-04 (Asia/Seoul 기준 어제)
- 실제 검색 기간: 2026-11-04 ~ 2026-12-04 (1일·7일 창에서는 기준을 충족하는 논문이 3편 미만이어서 30일로 확장)
- 검색어: `chest X-ray` (30일 창; 1일·7일 창은 `chest radiograph deep learning`)

## 코호트 개요 (집계 수준)

- 흉부 X선 272건, 5개 기관(INST01–05), 남녀 모두 포함, 성인 중심(연령 범위 약 11–85세)
- PA/AP 촬영이 혼합되어 있음
- 소견 라벨은 단일 소견과 다중 소견 조합(Atelectasis, Effusion, Infiltration, Cardiomegaly, Edema 등)이 혼재
- 영상 해상도와 픽셀 간격이 기관/장비별로 다양함

## 추천 논문

### 1. Imaging-based biological age gap and risk of mortality and incident diseases (npj Digital Medicine)
- 축: 기관 간 일반화, 임상 활용성 근거
- 링크: https://doi.org/10.1038/s41746-026-03472-x
- 관련성: 환자 코호트 기반 근거의 체계적 문헌고찰·메타분석으로, 영상 연령 격차와 사망·질환 발생의 연관을 정리합니다. 우리 데이터는 연령 분포가 넓고 다기관이라 영상 기반 위험 층화 개념과 이질성(I²=96.3%) 논의가 참고됩니다.
- 한계: 흉부 X선 특화 결과가 아니며, 우리 데이터에는 추적 관찰 결과(사망·발병)가 없어 검증할 수 없습니다.

### 2. Ordinal conformal partial-label prediction for medical image grading (Medical Image Analysis)
- 축: 라벨 잡음, 임상 활용성 근거
- 링크: https://doi.org/10.1016/j.media.2026.104399
- 관련성: 전문가 간 불일치로 인한 모호한 라벨을 다루고 신뢰구간 형태의 예측을 제시합니다. 우리 데이터의 다중 소견·불확실 라벨 처리에 참고됩니다.
- 한계: 방법론 중심이며 흉부 X선 코호트나 독자 연구가 없고, 우리 데이터의 라벨은 서수형 등급이 아닙니다.

### 3. Rethinking Contrastive Targets in Radiology Language-Image Pretraining (NeurIPS, arXiv)
- 축: 라벨 잡음, 다중 소견 라벨
- 링크: http://arxiv.org/abs/2611.24016v1
- 관련성: 영상-보고서 사전학습에서 여러 보고서가 동일 소견을 공유하는 문제를 다루며 흉부 X선에서 검증되었습니다. 우리 데이터도 다중 소견이 흔하고 판독문이 있어 관련됩니다.
- 한계: 순수 방법론 연구로 임상 환자 결과나 독자 연구가 없으며, 272건 규모에서는 사전학습 효과를 검증하기 어렵습니다.

## 선별 메모

30일 창에서도 흉부 X선 코호트 기반의 임상 검증 연구는 찾지 못했고, 위 3편은 관련성이 제한적입니다. 이미 `recommended/`에 있는 논문은 제외했습니다.
