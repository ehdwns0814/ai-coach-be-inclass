# MVP-FUNC-002-VISION: Vision Framework 키포인트 추출

## 1. 개요
### 목적
저장된 비디오 파일을 프레임 단위로 분석하여 인간의 신체 관절(Keypoints) 좌표를 추출합니다. Apple의 Vision 프레임워크를 활용합니다.

### 관련 REQ
- **MVP-FUNC-002**: Vision Framework로 17개 관절 추출

---

```yaml
task_id: "MVP-FUNC-002-VISION"
title: "On-Device Vision 기반 인체 관절 Keypoint 추출"
summary: >
  VNDetectHumanBodyPoseRequest를 사용하여 입력 비디오의 매 프레임마다
  17개 신체 관절의 정규화된 좌표(x, y)를 추출한다.
type: "functional"

req_ids: ["MVP-FUNC-002"]
component: ["ios.vision", "coreml"]

inputs:
  description: "로컬 비디오 파일 URL"
  constraints:
    - "사람의 전신이 포함되어야 함"

outputs:
  description: "프레임별 Keypoint 데이터 배열"
  structure: "[FrameIndex: [JointName: Point]]"

steps_hint:
  - "VNImageRequestHandler 생성 (비디오 URL 기반)"
  - "VNDetectHumanBodyPoseRequest 생성 및 Revision 설정"
  - "비디오의 각 프레임에 대해 request 수행"
  - "결과(VNHumanBodyPoseObservation)에서 recognizedPoints(.all) 추출"
  - "Confidence가 낮은 포인트(threshold < 0.3)는 필터링하거나 플래그 처리"

preconditions:
  - "MVP-FUNC-001에서 생성된 유효한 비디오 파일이 있어야 한다."

postconditions:
  - "10초(30fps=300프레임) 영상 기준, 약 300개의 포즈 데이터 세트가 반환되어야 한다."

exceptions:
  - "영상 내 사람이 감지되지 않는 경우 Error 반환"
  - "메모리 부족 경고 시 처리 로직(autoreleasepool 활용)"

tests:
  integration:
    - "샘플 영상을 넣었을 때 17개 포인트가 모두 포함된 결과가 나오는지 검증"

dependencies: ["MVP-FUNC-001-CAMERA"]

parallelizable: false
estimated_effort: "M"
priority: "Must"
agent_profile: ["ios", "vision"]
```




