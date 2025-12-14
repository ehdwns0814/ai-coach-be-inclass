# EPIC0-FE-MVP-PROTOTYPE: Coached MVP 프론트엔드 통합 프로토타입

## 1. 개요
### 목적
Coached(MVP)의 전체 사용자 흐름(촬영 -> 분석 -> 결과 -> 저장)을 연결하는 iOS 프론트엔드 프로토타입을 구현합니다. 실제 Vision 알고리즘이나 로컬 저장은 Mock으로 처리하되, 화면 전환과 UI 레이아웃, 상태 관리를 검증하는 것이 목표입니다.

### 관련 문서
- **SRS**: SRS-MVP-001 (Section 6. Core Flow)
- **PRD**: 10_1_AI-Powered...MVP_SRS.md

### 범위 (In-Scope)
- **메인 화면**: 촬영 시작 버튼
- **촬영 화면**: 카메라 프리뷰(Mock), 녹화 버튼, 10초 타이머 UI
- **분석 대기 화면**: 로딩 인디케이터
- **결과 화면**: 3대 지표(무릎각도, 케이던스, 상체기울기) 표시, 위험도(Safe/Danger) 표시
- **히스토리 화면**: 더미 데이터 리스트 표시

### 제외 범위 (Out-of-Scope)
- 실제 Vision Framework 연동 (Random/Dummy 데이터 사용)
- 실제 비디오 파일 저장 (메모리 상에서만 처리)
- 정교한 디자인 및 애니메이션

---

## 2. 처리 흐름 (Steps Hint)
1. **프로젝트 세팅**: iOS App (SwiftUI), MVVM 아키텍처 기본 구조 생성.
2. **네비게이션 구성**: `Main` -> `Camera` -> `Analysis` -> `Result` 흐름 연결.
3. **CameraView 구현**: `AVCaptureVideoPreviewLayer` 대용의 검은 배경 뷰 + 오버레이 UI 구현.
4. **AnalysisViewModel 구현**: 3초 딜레이 후 Random 결과 데이터를 반환하는 Mock 로직 구현.
5. **ResultView 구현**: 전달받은 결과 데이터를 텍스트와 색상(Green/Red)으로 표시.

---

```yaml
task_id: "EPIC0-FE-MVP-PROTOTYPE"
title: "Coached MVP 핵심 플로우 프론트엔드 프로토타입 구현"
summary: >
  실제 Vision 로직 없이 앱의 전체 화면 흐름(촬영-분석-결과)을 경험할 수 있는
  SwiftUI 기반 iOS 프로토타입 앱을 개발한다.
type: "functional"

epic: "EPIC_0_FE_PROTOTYPE"
req_ids: ["MVP-FUNC-001", "MVP-FUNC-004", "MVP-FUNC-006"]
component: ["frontend.ios", "ui"]

context:
  srs_section: "6. Core Flow"
  entities: ["AnalysisResult(Mock)"]

inputs:
  description: "사용자의 앱 실행 및 버튼 터치 이벤트"
  preloaded_state:
    - "Xcode 프로젝트가 생성되어 있어야 한다."

outputs:
  description: "화면 전환이 자연스럽게 이루어지는 실행 가능한 iOS 앱"
  success:
    ui_behavior: "촬영 버튼 -> 10초 카운트 -> 로딩 -> 결과 화면 진입 성공"

steps_hint:
  - "SwiftUI App LifeCycle 설정 및 NavigationStack 구성"
  - "CameraView: ZStack을 이용한 카메라 프리뷰(Color.black)와 컨트롤 UI 배치"
  - "AnalysisService(Mock): asyncAfter로 비동기 분석 흉내"
  - "ResultView: 바인딩된 AnalysisResult 객체 필드 표시"

preconditions:
  - "iOS 15.0+ 타겟 설정"

postconditions:
  - "사용자가 앱을 켜서 결과 화면까지 끊김 없이 도달할 수 있다."
  - "실제 카메라 권한이나 Vision 연산은 없어도 된다."

config:
  feature_flags:
    - "USE_MOCK_VISION_SERVICE: true"

tests:
  manual:
    - "촬영 버튼 누르고 10초 대기 시 결과 화면으로 넘어가는지 확인"
    - "결과 화면에서 '완료' 누르면 메인으로 복귀하는지 확인"

dependencies: []

parallelizable: true
estimated_effort: "S"
priority: "Must"
agent_profile: ["ios", "swiftui", "frontend"]

required_tools:
  languages: ["Swift"]
  frameworks: ["SwiftUI", "Combine"]

risk_notes:
  - "네비게이션 스택 관리가 꼬이지 않도록 주의 (Root Pop 처리 등)"
```




