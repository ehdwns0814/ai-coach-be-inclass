# PRD-SRS-Task 버전 관리 전략

## 1. 문서 3단계 구조
본 프로젝트는 다음 3단계 문서 구조를 가집니다.

1. **PRD (제품 요구사항 정의서)**: `2_핵심예제 분석자료/10_1_AI-Powered...MVP_SRS.md` (SRS와 통합 관리 중)
2. **SRS (소프트웨어 요구사항 명세서)**: `SRS-MVP-001` (동일 문서 내 정의)
3. **Task Definition (Task 정의서)**: `6_에이전트_Task_추출결과_Gem3Pro/tasks/` 하위 파일들

## 2. 버전 싱크 전략

### 2.1 변경 발생 시 대응
- **PRD/SRS 변경 시**:
  - 변경된 요구사항 ID(예: `MVP-FUNC-001`)를 `grep`으로 Task 정의서 내 `req_ids` 필드에서 검색합니다.
  - 검색된 Task 파일의 내용을 수동으로 검토하고 업데이트합니다.
  - 주요 변경 포인트: `inputs`, `outputs`, `postconditions`.

- **Task 구현 중 변경 필요 시**:
  - 구현 불가능하거나 비효율적인 요구사항 발견 시, 상위 문서(SRS) 수정을 먼저 제안합니다.
  - 단순 구현 디테일 변경은 Task 정의서만 업데이트하고, `history` 섹션에 기록합니다.

### 2.2 버전 태깅
- **Release 0.1 (PoC)**:
  - SRS: `SRS-MVP-001 v0.1`
  - Task Catalog: `TASK-CAT-v0.1`
  - 모든 `EPIC0` 및 `MVP-FUNC` Task 포함.

## 3. 에이전트 캐시 정책
- 에이전트는 작업 시작 시점에 최신 Task 정의서를 로드해야 합니다.
- 작업 도중 Task 정의서가 변경되면, 진행 중인 에이전트에게 중단(Abort) 또는 재로드(Reload) 시그널을 보내야 합니다.




