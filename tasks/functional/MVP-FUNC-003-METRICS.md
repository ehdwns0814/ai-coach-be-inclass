# MVP-FUNC-003-METRICS: 핵심 러닝 지표 계산

## 1. 개요
### 목적
추출된 Keypoint 좌표를 기하학적으로 계산하여 러닝 자세를 평가할 수 있는 핵심 지표(Metrics)를 산출합니다.

### 관련 REQ
- **MVP-FUNC-003**: 최소 3개 지표 산출

### MVP 대상 지표
1. **무릎 굽힘 각도 (Knee Flexion Angle)**: 착지 시 무릎의 최대 굽힘 각도.
2. **케이던스 (Cadence)**: 분당 발걸음 수 (SPM).
3. **상체 기울기 (Upper Body Lean)**: 수직선 대비 상체 전만 각도.

---

```yaml
task_id: "MVP-FUNC-003-METRICS"
title: "러닝 자세 핵심 3대 지표 계산 알고리즘 구현"
summary: >
  Vision 결과(Keypoints)를 입력받아 벡터 연산을 통해 무릎 각도, 케이던스, 상체 기울기를 계산하고
  각 지표의 평균/최대값을 도출한다.
type: "functional"

req_ids: ["MVP-FUNC-003"]
component: ["ios.logic", "math"]

inputs:
  description: "프레임별 Keypoint 데이터 배열 (from MVP-FUNC-002)"

outputs:
  description: "계산된 지표 값 및 메타데이터"
  structure:
    kneeAngle: Float (degrees)
    cadence: Int (spm)
    upperBodyLean: Float (degrees)

steps_hint:
  - "Gait Cycle 감지: 발목의 y좌표 변화를 분석하여 Stance Phase 식별"
  - "무릎 각도: 엉덩이-무릎-발목 3점의 사이각 계산 (Vector Dot Product)"
  - "케이던스: (총 걸음 수 / 영상 시간) * 60"
  - "상체 기울기: 엉덩이-어깨 벡터와 수직축(Y축) 간의 각도 계산"
  - "이상치(Outlier) 제거 및 평균값 산출"

preconditions:
  - "MVP-FUNC-002의 분석 결과가 있어야 한다."

postconditions:
  - "각 지표가 생체역학적으로 타당한 범위 내의 값으로 산출되어야 한다."
  - "값 산출 실패 시(데이터 부족 등) nil 또는 0 처리"

tests:
  unit:
    - "정해진 좌표 세트(Test Case) 입력 시 예상된 각도가 나오는지 검증"

dependencies: ["MVP-FUNC-002-VISION"]

parallelizable: true
estimated_effort: "M"
priority: "Must"
agent_profile: ["ios", "algorithm"]
```




