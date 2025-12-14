# AI 에이전트용 Task 정의서 활용 가이드

## 1. 개요
이 가이드는 `Coached (MVP)` 프로젝트의 AI 에이전틱 프로그래밍을 위해 작성된 Task 정의서의 구조와 활용 방법을 설명합니다. 개발자 및 에이전트 오케스트레이터는 이 가이드를 통해 Task 정의서를 일관되게 해석하고 실행해야 합니다.

## 2. Task 정의서 구조
모든 Task 정의서는 **Human-readable Markdown 섹션**과 **Machine-readable YAML 블록**으로 구성됩니다.

### 2.1 파일 구조
- `tasks/functional/`: 기능 요구사항(REQ-FUNC) 기반 Task
- `tasks/non-functional/`: 비기능 요구사항(REQ-NF) 및 횡단 관심사 기반 Task
- `docs/`: 가이드 및 전략 문서

### 2.2 YAML 필드 설명
- `task_id`: Task의 고유 식별자 (예: `MVP-FUNC-001-BE-01`)
- `req_ids`: 관련된 SRS 요구사항 ID 목록 (예: `["MVP-FUNC-001"]`)
- `type`: `functional` 또는 `non_functional`
- `agent_profile`: 이 Task를 수행하기 적합한 에이전트 태그 (예: `["ios", "swift", "vision"]`)
- `parallelizable`: 병렬 실행 가능 여부 (`true`, `false`, `conditional`)
- `dependencies`: 선행되어야 할 Task ID 목록
- `inputs`/`outputs`: 에이전트가 이해해야 할 입력/출력 데이터 명세

## 3. 활용 시나리오

### 3.1 단일 Task 실행
1. 에이전트에게 `.md` 파일 전체를 제공합니다.
2. 에이전트는 YAML 블록을 파싱하여 기술적 제약사항과 입출력을 파악합니다.
3. Markdown 본문의 상세 설명과 문맥을 참조하여 코드를 구현합니다.

### 3.2 병렬 실행 및 오케스트레이션
1. 전체 Task 파일들의 YAML 헤더만 스캔하여 의존성 그래프(DAG)를 구성합니다.
2. `dependencies`가 모두 해결된 Task 중 `parallelizable: true`인 것들을 식별합니다.
3. `agent_profile`에 맞는 전문 에이전트에게 Task를 분배합니다.
   - 예: `frontend` 태그 -> UI 구현 에이전트, `vision` 태그 -> CoreML/Vision 에이전트

### 3.3 검증 및 피드백
1. `postconditions`와 `tests` 필드에 정의된 조건을 만족하는지 검증합니다.
2. 구현 중 발견된 모호함이나 불가능한 조건은 Task 정의서 수정 제안으로 피드백합니다.




