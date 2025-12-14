# MVP-NF-PERF-LATENCY: 분석 성능 최적화

## 1. 개요
### 목적
사용자가 촬영 후 결과를 확인하기까지의 대기 시간을 최소화합니다.

### 관련 REQ
- **Metric**: 분석 시간
- **Target**: 평균 20초 이내

---

```yaml
task_id: "MVP-NF-PERF-LATENCY"
title: "Vision 분석 파이프라인 성능 최적화"
summary: >
  10초(300프레임) 영상 분석이 iPhone 12 기준 20초 이내에 완료되도록
  프레임 드랍, 해상도 리사이징, 병렬 처리 등을 적용한다.
type: "non_functional"

req_ids: ["MVP-NF-PERF"]
category: "performance"
labels: ["performance:latency", "vision"]

context:
  srs_section: "4. Non-Functional Requirements"

requirements:
  kpis:
    - "iPhone 12 기준 10초 영상 분석 시간 <= 20s"

steps_hint:
  - "Vision Request의 QoS를 userInitiated로 설정"
  - "모든 프레임을 분석하지 않고, 2~3프레임마다 1번씩 샘플링 분석 고려"
  - "불필요한 메인 스레드 점유 구간 제거"
  - "Instruments(Time Profiler)를 이용한 병목 구간 측정"

tests:
  - "XCTestPerformance로 분석 함수 실행 시간 측정"

dependencies: ["MVP-FUNC-002-VISION"]

parallelizable: true
estimated_effort: "M"
priority: "Must"
agent_profile: ["ios", "optimization"]
```




