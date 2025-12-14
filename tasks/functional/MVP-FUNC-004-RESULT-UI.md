# MVP-FUNC-004-RESULT-UI: 분석 결과 표시 및 피드백

## 1. 개요
### 목적
계산된 지표를 사용자에게 직관적으로 보여주고, 안전/주의/위험 상태를 색상으로 피드백합니다.

### 관련 REQ
- **MVP-FUNC-004**: 텍스트 UI로 위험도 표시

---

```yaml
task_id: "MVP-FUNC-004-RESULT-UI"
title: "분석 결과 대시보드 및 피드백 UI 구현"
summary: >
  계산된 지표 값을 텍스트와 Progress Bar 형태로 표시하고,
  임계값(Threshold)에 따라 Safe(Green)/Caution(Yellow)/Danger(Red)로 시각화한다.
type: "functional"

req_ids: ["MVP-FUNC-004"]
component: ["ios.ui", "swiftui"]

inputs:
  description: "AnalysisResult 객체 (지표 값 포함)"
  config:
    thresholds:
      kneeAngle: { min: 140, max: 180 }
      cadence: { min: 160, max: 200 }

outputs:
  description: "결과 화면 View"

steps_hint:
  - "지표별 카드를 구성하고 수치 표시"
  - "수치에 따른 Risk Level 판별 로직 적용 (ViewModel)"
  - "Risk Level에 따른 색상(Color) 및 아이콘(Image) 바인딩"
  - "전체적인 종합 의견(Overall Feedback) 텍스트 생성"

preconditions:
  - "MVP-FUNC-003의 지표 계산이 완료되어야 한다."

postconditions:
  - "사용자가 자신의 상태를 직관적으로(3초 내) 인지할 수 있어야 한다."

dependencies: ["MVP-FUNC-003-METRICS"]

parallelizable: true
estimated_effort: "S"
priority: "Must"
agent_profile: ["ios", "swiftui"]
```




