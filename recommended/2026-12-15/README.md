# 2026-12-15 논문 추천

> **의사 검토 필수**: 아래 추천은 자동 선별 결과이며 임상 적용 전 의사의 검토가 필요합니다.

- 연구 날짜: 2026-12-15 (Asia/Seoul 기준 어제)
- 실제 검색 기간: 2026-11-16 ~ 2026-12-15 (1일·7일 창에서는 기준을 충족하는 논문이 3편 미만이어서 30일로 확장)
- 검색어: `chest radiograph deep learning`

## 코호트 개요 (집계 수준)

- 흉부 X선 272건, 환자 약 153명, 5개 기관, 장비 9종; 전량 합성(is_synthetic) 데이터
- 남녀 모두 포함, 성인 중심(연령 약 9–87세), PA/AP 촬영 혼재
- 약 절반(약 54%)이 소견 없음이며, 나머지는 Infiltration, Atelectasis, Fibrosis, Nodule, Effusion 등 단일·다중 소견 라벨
- 65세 이상은 57건(약 절반이 이상 소견)

## 추천 논문

### 1. Development and multi-cohort validation of frailty screening from chest radiographs using deep learning (npj Digital Medicine)
- 축: 기관 간 일반화, 임상 활용성 근거
- 링크: https://doi.org/10.1038/s41746-026-03567-5
- 관련성: 일상 흉부 X선에서 노쇠를 평가하고 독립 코호트와 MIMIC-IV에서 외부 검증 및 사망 예측을 보고한 환자 코호트 연구입니다. 우리 데이터는 흉부 X선이며 고령 환자(65세 이상 57건)와 5개 기관이 포함되어 있어 기관 간 일반화 점검에 참고됩니다.
- 한계: 우리 데이터에는 노쇠 척도·노인 평가·추적 결과가 없어 모델을 검증할 수 없고, 규모(272건)도 작으며 합성 데이터입니다.

### 2. Lessons learned from deploying imaging AI with the open PACS-AI platform (npj Digital Medicine)
- 축: 기관 간 일반화, 임상 활용성 근거
- 링크: https://doi.org/10.1038/s41746-026-03577-3
- 관련성: 6개 기관에서의 영상 AI 실제 배치 경험(작업 성공률 93.5%)과 운영 준비도 vs. 임상 승인의 구분을 다룹니다. 다기관·다장비인 우리 데이터를 임상 환경에 적용할 때의 통합·거버넌스 고려에 참고됩니다.
- 한계: 혈관조영 모델 중심이며 흉부 X선 진단 성능이나 환자 결과 근거는 없습니다(저자도 환자 결과 효과는 미확립이라 명시).

### 3. Bidirectional human-AI collaboration in brain tumour assessment improves both expert human and AI agent performance (Nature Communications)
- 축: 독자 연구·워크플로, 임상 활용성 근거
- 링크: https://doi.org/10.1038/s41467-026-79653-9
- 관련성: 영상의학과 전문의 11명, 564례의 전향적 무작위 교차 독자 연구로 AI 보조 시 정확도 향상과 판독 시간 단축을 보고합니다. 우리 데이터 기반 모델을 임상에서 평가할 때의 독자 연구 설계에 참고됩니다.
- 한계: 뇌 MRI 과제이며 흉부 X선이 아니므로 결과를 직접 전이할 수 없고, 우리 데이터에는 판독자 성능 비교 자료가 없습니다.

## 선별 메모

1일 창에서는 1편(노쇠)만 해당되어 7일, 30일로 확장했습니다. 흉부 X선에 직접 해당하는 논문은 1편뿐이며 나머지는 임상 근거(다기관 배치, 독자 연구) 측면의 간접 관련성입니다. 이미 `recommended/`에 있는 논문과 방법론 중심이거나 무관한 논문(신장 초음파, 척추 CT, 유방 초음파 등)은 제외했습니다. 모든 추천은 의사 검토가 필요합니다.
