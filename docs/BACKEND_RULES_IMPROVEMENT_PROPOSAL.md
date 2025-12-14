# 백엔드 개발 규칙 개선안

**작성일**: 2024-12-07  
**목적**: 백엔드 개발에 맞게 기존 규칙 수정 및 부족한 규칙 추가

---

## 1. 분석 결과 요약

### 1.1 현재 규칙 상태
현재 `.cursor/rules/` 디렉토리에 총 **20개의 규칙 파일**이 있으며, 대부분 백엔드 개발에 적합하게 작성되어 있습니다.

### 1.2 백엔드 프로젝트 컨텍스트
- **프로젝트**: Coached Backend Service (Spring Boot 3.x + Java 17+)
- **목적**: Post-MVP 기능을 위한 백엔드 인프라 (사용자 관리, 데이터 동기화, 이벤트 처리, 알림)
- **기술 스택**: Spring Boot, PostgreSQL, Redis, Kafka, JWT 인증

---

## 2. 개선된 규칙 파일

### 2.1 수정된 규칙

#### ✅ `101-build-and-env-setup.mdc` (개선 완료)
**문제점**:
- 너무 간단하고 구체적이지 않음
- Spring Boot/Gradle에 대한 구체적인 가이드 부재

**개선 사항**:
- Spring Boot + Gradle 빌드 명령어 추가
- 환경 변수 예시 추가 (Database, Redis, Kafka, JWT)
- Docker Compose 설정 가이드 추가
- 프로덕션 환경 변수 관리 가이드 추가

#### ✅ `302-rest-api-design-rules.mdc` (개선 완료)
**추가 사항**:
- API 버전 관리 전략 섹션 추가
- URL Path 버전 관리 가이드
- Deprecation 처리 방법
- OpenAPI 문서화 개선 사항

#### ✅ `309-testing-strategy-rules.mdc` (개선 완료)
**추가 사항**:
- 테스트 데이터 관리 섹션 추가
- 외부 서비스 모킹 가이드
- 성능 테스트 가이드
- 커버리지 도구 (JaCoCo) 언급

### 2.2 새로 추가된 규칙

#### ✨ `306-security-authentication-rules.mdc` (신규)
**목적**: 보안 및 인증 관련 규칙 정의

**주요 내용**:
- JWT 기반 인증 전략
- Spring Security 설정 가이드
- 비밀번호 보안 (BCrypt)
- API 보안 모범 사례 (Rate Limiting, Input Validation)
- 데이터 암호화 (At Rest, In Transit)
- 역할 기반 접근 제어 (RBAC)
- 보안 헤더 설정
- 건강 데이터 보호 (GDPR/HIPAA 고려사항)

#### ✨ `307-logging-monitoring-rules.mdc` (신규)
**목적**: 로깅 및 모니터링 규칙 정의

**주요 내용**:
- SLF4J + Logback 사용 가이드
- 구조화된 로깅 (JSON 형식)
- Correlation ID 사용
- 예외 로깅 모범 사례
- 성능 로깅 (느린 쿼리, API 응답 시간)
- Spring Boot Actuator 사용
- Micrometer 메트릭
- 로그 설정 (환경별)

#### ✨ `310-environment-config-rules.mdc` (신규)
**목적**: 환경별 설정 관리 규칙 정의

**주요 내용**:
- 프로파일 관리 (dev, test, staging, prod)
- 외부화된 설정 (환경 변수)
- 타입 안전한 설정 (`@ConfigurationProperties`)
- 데이터베이스 연결 풀 설정
- 기능 플래그 구현
- 환경 변수 네이밍 컨벤션
- 설정 검증 (시작 시)
- Docker/Kubernetes 설정

---

## 3. 기존 규칙 검토 결과

### 3.1 적절한 규칙 (수정 불필요)

| 파일명 | 상태 | 비고 |
|--------|------|------|
| `001-project-overview.mdc` | ✅ 적절 | 프로젝트 개요 명확 |
| `002-tech-stack.mdc` | ✅ 적절 | 기술 스택 정의 명확 |
| `003-development-guidelines.mdc` | ✅ 적절 | 개발 가이드라인 적절 |
| `100-error-fixing-process.mdc` | ✅ 적절 | 범용적, 문제 없음 |
| `102-gitflow-agent.mdc` | ✅ 적절 | Git Flow 규칙 적절 |
| `201-github-issue-project-management.mdc` | ✅ 적절 | 백엔드에 맞게 작성됨 |
| `203-duplicate-rule-github-issue-by-gh-cmd.mdc` | ✅ 적절 | 이슈 자동화 규칙 적절 |
| `301-spring-boot-architecture-rules.mdc` | ✅ 적절 | 아키텍처 규칙 명확 |
| `303-spring-redis-lettuce-redisson-rules.mdc` | ✅ 적절 | Redis 클라이언트 선택 규칙 적절 |
| `304-kafka-data-pipeline-rules.mdc` | ✅ 적절 | Kafka 토픽/파티션 전략 적절 |
| `305-kafka-msa-saga-pattern-rules.mdc` | ✅ 적절 | Saga 패턴 규칙 적절 |
| `308-jpa-database-rules.mdc` | ✅ 적절 | JPA 모범 사례 명확 |

### 3.2 개선이 필요한 규칙

| 파일명 | 문제점 | 개선 상태 |
|--------|--------|-----------|
| `101-build-and-env-setup.mdc` | 너무 간단함, 구체성 부족 | ✅ 개선 완료 |
| `302-rest-api-design-rules.mdc` | API 버전 관리 세부사항 부족 | ✅ 개선 완료 |
| `309-testing-strategy-rules.mdc` | 테스트 데이터 관리, 모킹 가이드 부족 | ✅ 개선 완료 |

---

## 4. 추가 고려 사항

### 4.1 향후 추가 가능한 규칙 (선택사항)

1. **`311-api-documentation-rules.mdc`** (선택)
   - OpenAPI/Swagger 문서화 표준
   - API 문서 자동화
   - 문서 버전 관리

2. **`312-docker-deployment-rules.mdc`** (선택)
   - Docker 이미지 빌드 규칙
   - 멀티 스테이지 빌드
   - 컨테이너 보안

3. **`313-performance-optimization-rules.mdc`** (선택)
   - 쿼리 최적화 가이드
   - 캐싱 전략
   - 비동기 처리 패턴

### 4.2 프로젝트 특화 고려사항

현재 프로젝트는 **Post-MVP 백엔드**이므로:
- ✅ 사용자 인증/인가 규칙 (추가 완료)
- ✅ 건강 데이터 보호 규칙 (306에 포함)
- ✅ 이벤트 처리 규칙 (304, 305에 포함)
- ✅ 알림 서비스 규칙 (향후 필요 시 추가)

---

## 5. 규칙 적용 우선순위

### 필수 규칙 (Always Apply)
- `001-project-overview.mdc`
- `002-tech-stack.mdc`
- `003-development-guidelines.mdc`
- `301-spring-boot-architecture-rules.mdc`
- `302-rest-api-design-rules.mdc`
- `306-security-authentication-rules.mdc` ⭐ 신규
- `307-logging-monitoring-rules.mdc` ⭐ 신규
- `308-jpa-database-rules.mdc`
- `309-testing-strategy-rules.mdc`
- `310-environment-config-rules.mdc` ⭐ 신규

### 선택적 규칙 (Context-Specific)
- `303-spring-redis-lettuce-redisson-rules.mdc` (Redis 사용 시)
- `304-kafka-data-pipeline-rules.mdc` (Kafka 사용 시)
- `305-kafka-msa-saga-pattern-rules.mdc` (Saga 패턴 사용 시)
- `101-build-and-env-setup.mdc` (빌드/배포 시)

---

## 6. 다음 단계

1. ✅ 규칙 파일 수정/추가 완료
2. ⏭️ 개발 시작 시 규칙 적용 확인
3. ⏭️ 필요 시 추가 규칙 보완

---

## 7. 참고 사항

- 모든 규칙은 **Spring Boot 3.x + Java 17+** 기준으로 작성됨
- 프로젝트의 **Post-MVP 목적**에 맞게 규칙이 구성됨
- 규칙은 **점진적으로 개선** 가능 (필요 시 추가/수정)

---

**작성자**: AI Assistant  
**검토 필요**: Engineering Lead, Backend Team

