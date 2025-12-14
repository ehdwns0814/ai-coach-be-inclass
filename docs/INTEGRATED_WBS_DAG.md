# Integrated Task Tree (WBS) & Dependency Graph (DAG)

## 1\. Work Breakdown Structure (WBS)

### **EPIC 0: Core Video Capture & UI Foundation**

  - **Feature: Video Recording**
      - `MVP-FE-001`: 10초 자동 녹화 기능 구현
      - `MVP-FE-002`: 촬영 가이드 UI (측면 2\~3m 거리 안내)
      - `MVP-FE-003`: 재촬영 버튼 및 프리뷰 화면 구현
  - **Feature: App Shell & Navigation**
      - `MVP-FE-004`: 메인 화면 및 탭 네비게이션 구조 (촬영/기록)
      - `MVP-FE-005`: 온보딩 화면 (첫 실행 시 사용 가이드)

### **EPIC 1: AI Pose Analysis Engine (Core Value)**

  - **Feature: Keypoint Extraction**
      - `MVP-AI-001`: Vision Framework 통합 (17개 관절 추출)
      - `MVP-AI-002`: 프레임별 키포인트 데이터 수집 및 정규화
      - `MVP-AI-003`: 인식 실패 케이스 핸들링 (가이드 재표시)
  - **Feature: Metrics Calculation**
      - `MVP-AI-004`: 무릎 각도(Knee Angle) 계산 로직 구현
      - `MVP-AI-005`: 케이던스(Cadence) 계산 로직 구현
      - `MVP-AI-006`: 상체 기울기(Upper Body Lean) 계산 로직 구현
      - `MVP-AI-007`: 위험도 3단계 분류 알고리즘 (Safe/Caution/Danger)

### **EPIC 2: Result Display & Feedback UI**

  - **Feature: Result Screen**
      - `MVP-FE-006`: 지표별 카드 UI (3개 지표 + 색상 코드)
      - `MVP-FE-007`: 위험 항목 설명 텍스트 표시
      - `MVP-FE-008`: 분석 진행 표시 화면 (로딩 인디케이터)
  - **Feature: Result Interpretation**
      - `MVP-BE-001`: 지표별 정상 범위 정의 및 비교 로직
      - `MVP-BE-002`: 위험도별 피드백 메시지 생성 로직

### **EPIC 3: Local Data Persistence**

  - **Feature: Data Storage**
      - `MVP-BE-003`: CoreData 스키마 정의 (AnalysisResult 모델)
      - `MVP-BE-004`: JSON 직렬화/역직렬화 로직
      - `MVP-BE-005`: 최근 5개 기록 저장 및 조회 API
  - **Feature: History View**
      - `MVP-FE-009`: 기록 리스트 화면 (날짜별 정렬)
      - `MVP-FE-010`: 개별 기록 상세 화면 (재표시)

### **EPIC 4: Quality Assurance & Optimization**

  - **Feature: Performance Optimization**
      - `MVP-NF-001`: 분석 시간 ≤ 20초 검증 및 최적화
      - `MVP-NF-002`: 메모리 사용량 ≤ 200MB 검증
      - `MVP-NF-003`: 크래시 리포팅 설정 (Firebase Crashlytics)
  - **Feature: Testing & Validation**
      - `MVP-QA-001`: 단위 테스트 작성 (지표 계산 로직)
      - `MVP-QA-002`: UI 테스트 작성 (주요 사용자 플로우)
      - `MVP-QA-003`: 실제 러닝 영상 50개로 AI 인식 성공률 검증

-----

## 2\. Dependency Graph (DAG)

### **Flow 1: Foundation Setup & UI**

```mermaid
graph TD
    Start[Project Init] --> MVP-FE-004
    MVP-FE-004[App Shell & Nav] --> MVP-FE-005[Onboarding]
    MVP-FE-004 --> MVP-FE-001[10s Auto Recording]
    MVP-FE-001 --> MVP-FE-002[Recording Guide UI]
    MVP-FE-002 --> MVP-FE-003[Retake & Preview]
```

### **Flow 2: AI Engine Development**

```mermaid
graph TD
    MVP-FE-003 --> MVP-AI-001[Vision Framework Integration]
    MVP-AI-001 --> MVP-AI-002[Keypoint Data Collection]
    MVP-AI-002 --> MVP-AI-003[Error Handling]
    
    MVP-AI-002 --> MVP-AI-004[Knee Angle]
    MVP-AI-002 --> MVP-AI-005[Cadence]
    MVP-AI-002 --> MVP-AI-006[Body Lean]
    
    MVP-AI-004 --> MVP-AI-007[Risk Classification]
    MVP-AI-005 --> MVP-AI-007
    MVP-AI-006 --> MVP-AI-007
```

### **Flow 3: Result Display & Storage**

```mermaid
graph TD
    MVP-AI-007 --> MVP-BE-001[Normal Range Def]
    MVP-BE-001 --> MVP-BE-002[Feedback Logic]
    
    MVP-BE-002 --> MVP-FE-006[Result Card UI]
    MVP-BE-002 --> MVP-FE-007[Risk Text]
    MVP-AI-007 --> MVP-FE-008[Loading UI]
    
    MVP-FE-006 --> MVP-BE-003[CoreData Schema]
    MVP-BE-003 --> MVP-BE-004[Serialization]
    MVP-BE-004 --> MVP-BE-005[History API]
```

### **Flow 4: History & QA Integration**

```mermaid
graph TD
    MVP-BE-005 --> MVP-FE-009[History List]
    MVP-FE-009 --> MVP-FE-010[Detail View]
    
    subgraph "QA & NFR"
    MVP-BE-005 --> MVP-QA-001[Unit Tests]
    MVP-FE-010 --> MVP-QA-002[UI Tests]
    
    MVP-AI-007 --> MVP-NF-001[Performance Check]
    MVP-NF-001 --> MVP-NF-002[Memory Check]
    MVP-NF-002 --> MVP-NF-003[Crashlytics]
    
    MVP-QA-001 --> MVP-QA-003[AI Validation]
    end
```

### **Execution Strategy**

1.  **Phase 1 (Foundation)**: `MVP-FE-001`\~`005`를 수행하여 10초 영상 촬영 및 가이드 UI, 기본 앱 구조 완성.
2.  **Phase 2 (AI Engine)**: Vision Framework 연동(`MVP-AI-001`) 및 3대 핵심 지표(무릎, 케이던스, 기울기) 계산 로직 구현.
3.  **Phase 3 (Result & Storage)**: 위험도 분석 로직(`MVP-BE-001`, `002`)과 결과 화면(`MVP-FE-006`)을 연결하고 CoreData 저장소 구축.
4.  **Phase 4 (History & QA)**: 히스토리 기능 구현 및 성능 최적화(`MVP-NF-XXX`), 실제 영상 기반 AI 정확도 검증 수행.