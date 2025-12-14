# MVP-FUNC-001-CAMERA: 비디오 촬영 및 제어 기능

## 1. 개요
### 목적
사용자가 자신의 러닝 자세를 10초간 촬영하고, 해당 영상을 파일로 저장하는 기능을 구현합니다. Vision 분석을 위한 고품질 입력 영상을 확보하는 것이 핵심입니다.

### 관련 REQ
- **MVP-FUNC-001**: 10초 자동 녹화, 재촬영 가능

### 범위
- 전면/후면 카메라 전환 (MVP는 후면 권장)
- 10초 타이머 및 진행률 표시 바
- 촬영 종료 후 파일 임시 저장

---

```yaml
task_id: "MVP-FUNC-001-CAMERA"
title: "10초 러닝 영상 촬영 및 로컬 파일 생성"
summary: >
  AVFoundation을 사용하여 10초 동안 영상을 녹화하고,
  지정된 샌드박스 경로에 .mov 파일로 저장한다.
type: "functional"

req_ids: ["MVP-FUNC-001"]
component: ["ios.camera", "avfoundation"]

context:
  srs_section: "3. Functional Requirements"

inputs:
  description: "사용자의 촬영 시작 인터랙션"
  config:
    resolution: "1080p (1920x1080)"
    fps: "30fps or 60fps"

outputs:
  description: "녹화된 비디오 파일의 로컬 URL"
  success:
    file_exists: true
    duration: "approx. 10.0 sec"

steps_hint:
  - "AVCaptureSession 구성 (Video Input, Audio Input, MovieFileOutput)"
  - "AVCaptureVideoPreviewLayer를 UI에 연결"
  - "녹화 시작(startRecording) 및 Timer로 10초 카운트"
  - "10초 도달 시 녹화 중단(stopRecording)"
  - "AVCaptureFileOutputRecordingDelegate에서 저장 완료 콜백 처리"

preconditions:
  - "카메라 및 마이크 권한이 승인되어야 한다."

postconditions:
  - "Temporary Directory에 녹화된 파일이 존재해야 한다."
  - "녹화 중단 후 UI가 '분석 중' 상태로 전환 가능한 이벤트를 발생시켜야 한다."

exceptions:
  - "저장 공간 부족 시 에러 알림"
  - "녹화 중 전화 수신 등 인터럽트 발생 시 녹화 취소 및 재촬영 유도"

tests:
  unit:
    - "10초 타이머 로직 테스트"
  manual:
    - "실제 디바이스에서 촬영 후 갤러리 저장(디버깅용)하여 영상 확인"

dependencies: []

parallelizable: true
estimated_effort: "M"
priority: "Must"
agent_profile: ["ios", "avfoundation"]
```




