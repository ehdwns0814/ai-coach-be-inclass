# MVP-NF-ACCURACY: AI 인식 정확도 검증

## 1. 개요
### 목적
사용자 환경(조명, 배경, 옷차림)에 따른 Vision 인식 실패율을 관리합니다.

### 관련 REQ
- **Target**: AI 인식 성공률 70% 이상

---

```yaml
task_id: "MVP-NF-ACCURACY"
title: "Vision 인식률 모니터링 및 가이드 개선"
summary: >
  다양한 환경에서의 테스트셋을 구축하여 인식 성공률을 측정하고,
  실패율을 줄이기 위해 촬영 가이드 UI를 개선한다.
type: "non_functional"

req_ids: ["MVP-NF-ACCURACY"]
category: "quality"

requirements:
  kpis:
    - "Test Dataset(50개) 기준 17개 키포인트 검출 성공률 >= 70%"

steps_hint:
  - "Golden Dataset(다양한 환경의 10초 러닝 영상) 수집"
  - "각 영상에 대해 Vision 분석 수행 후 Confidence Score 로깅"
  - "인식 실패 주 원인(거리, 조명) 파악 후 촬영 전 가이드 문구 구체화"

dependencies: ["MVP-FUNC-001-CAMERA"]

priority: "Should"
agent_profile: ["qa", "data"]
```

---
# MVP-NF-STABILITY: 앱 안정성 확보

## 1. 개요
### 목적
Vision 연산 시 메모리 폭증으로 인한 OOM(Out of Memory) 크래시를 방지합니다.

### 관련 REQ
- **Target**: 앱 크래시율 1% 미만

---

```yaml
task_id: "MVP-NF-STABILITY"
title: "메모리 누수 탐지 및 안정성 확보"
summary: >
  고해상도 영상 처리 시 발생하는 메모리 스파이크를 제어하고,
  장시간 사용 시에도 앱이 종료되지 않도록 관리한다.
type: "non_functional"

req_ids: ["MVP-NF-STABILITY"]
category: "operations"

steps_hint:
  - "autoreleasepool 블록을 사용하여 루프 내 임시 객체 즉시 해제"
  - "고해상도(4K) 입력 시 자동으로 FHD 다운샘플링 처리"
  - "MetricKit 연동하여 크래시 로그 수집 (MVP 단계에선 선택사항)"

priority: "Must"
agent_profile: ["ios", "optimization"]
```

---
# MVP-NF-PRIVACY: 데이터 로컬 보안

## 1. 개요
### 목적
사용자의 민감한 신체 영상 데이터가 외부로 유출되지 않도록 보장합니다.

### 관련 REQ
- **Target**: 디바이스 내 저장 전용

---

```yaml
task_id: "MVP-NF-PRIVACY"
title: "영상 및 분석 데이터의 로컬 샌드박스 격리"
summary: >
  모든 데이터는 App Sandbox 내부에만 저장하고,
  클라우드 백업이나 외부 전송 로직이 없음을 검증한다.
type: "non_functional"

req_ids: ["MVP-NF-PRIVACY"]
category: "security"

steps_hint:
  - "Info.plist에 Photo Library Add Usage Description만 추가 (Read 권한 최소화)"
  - "네트워크 권한 사용 로직 부재 확인"
  - "앱 삭제 시 데이터가 함께 삭제되는지 검증 (Sandbox 기본 동작)"

priority: "Must"
agent_profile: ["security"]
```




