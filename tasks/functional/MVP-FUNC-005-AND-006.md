# MVP-FUNC-005-LOCAL-SAVE: 분석 결과 로컬 파일 저장

## 1. 개요
### 목적
분석이 완료된 데이터를 JSON 파일 형태로 디바이스 내부에 영구 저장합니다.

### 관련 REQ
- **MVP-FUNC-005**: JSON 기반 파일 저장

---

```yaml
task_id: "MVP-FUNC-005-LOCAL-SAVE"
title: "분석 결과 JSON 직렬화 및 로컬 저장"
summary: >
  AnalysisResult 객체를 JSON으로 인코딩하여
  앱의 Documents 디렉토리에 타임스탬프 이름으로 저장한다.
type: "functional"

req_ids: ["MVP-FUNC-005"]
component: ["ios.data", "filemanager"]

inputs:
  description: "AnalysisResult 객체"

outputs:
  description: "저장된 JSON 파일 경로"

steps_hint:
  - "AnalysisResult 구조체에 Codable 프로토콜 채택"
  - "JSONEncoder로 데이터 직렬화"
  - "FileManager를 사용하여 Documents/Analysis/ 경로에 파일 쓰기"
  - "파일명 포맷: analysis_YYYYMMDD_HHmmss.json"

preconditions:
  - "분석 결과 데이터가 존재해야 한다."

postconditions:
  - "앱을 재실행해도 데이터가 유지되어야 한다."

dependencies: ["MVP-FUNC-003-METRICS"]

parallelizable: true
estimated_effort: "S"
priority: "Must"
agent_profile: ["ios", "data"]
```

---
# MVP-FUNC-006-HISTORY: 단순 기록 조회

## 1. 개요
### 목적
저장된 과거 분석 기록을 목록 형태로 사용자에게 제공합니다.

### 관련 REQ
- **MVP-FUNC-006**: 최근 5개 기록 리스트 출력

---

```yaml
task_id: "MVP-FUNC-006-HISTORY"
title: "과거 분석 이력 리스트 조회 UI"
summary: >
  로컬에 저장된 JSON 파일들을 역직렬화하여
  날짜순(최신순)으로 정렬하고 리스트 UI에 바인딩한다.
type: "functional"

req_ids: ["MVP-FUNC-006"]
component: ["ios.ui", "data"]

inputs:
  description: "Documents 디렉토리 내 JSON 파일 목록"

outputs:
  description: "히스토리 리스트 View"

steps_hint:
  - "FileManager로 저장된 파일 목록 스캔"
  - "각 파일을 읽어 AnalysisResult로 디코딩 (비동기 처리 권장)"
  - "createdAt 기준으로 내림차순 정렬"
  - "최근 5개 항목만 슬라이싱하여 UI 표시"

preconditions:
  - "저장된 데이터 파일이 최소 1개 이상 존재해야 확인 가능"

dependencies: ["MVP-FUNC-005-LOCAL-SAVE"]

parallelizable: true
estimated_effort: "S"
priority: "Should"
agent_profile: ["ios", "swiftui"]
```




