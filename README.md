# kotlin-spring-convention

Kotlin + Spring Boot 백엔드 프로젝트를 위한 컨벤션 가이드.

헥사고날 아키텍처(Ports & Adapters) 기반으로, 도메인 설계부터 인프라 구성까지 전 계층의 코드 작성 규칙을 정의한다.

## Stack

| 항목 | 기술 |
|---|---|
| Language | Kotlin |
| Runtime | JVM 21 (LTS), 신규 WebMVC 프로젝트는 Virtual Thread 기본 활성화 |
| Framework | Spring Boot 3.x (WebMVC) |
| ORM / SQL | JPA + jOOQ DSLContext |
| DB | MySQL, PostgreSQL, MongoDB |
| Cache | Caffeine (Local), Redis (Remote) |
| Messaging | Kafka, Spring Event |
| Security | JWT (Stateless) |
| Storage | Local, AWS S3 (Pre-signed URL) |
| Cloud | AWS, NCP |
| Infra | Redis, Kafka, Slack |
| Build | Gradle (buildSrc, *Libs.kt) |
| Migration | Flyway |

## Structure

```
kotlin-spring-convention/
├── AGENTS.md               ← Codex 프로젝트 지침
├── CLAUDE.md               ← Claude Code에서 공통 지침 불러오기
├── SKILL.md                ← 공통 컨벤션 요약 및 상세 문서 색인
├── stack.md                ← 기술 스택, Virtual Thread, JPA vs jOOQ
│
├── domains/                ← 헥사고날 아키텍처 계층별 컨벤션
│   ├── domain/             ← Aggregate, Entity, VO, Spec, Policy, Event, Exception
│   ├── application/        ← UseCase, Service, Input/Output Ports
│   └── adapter/            ← REST, Web, Kafka, Schedule, JPA, jOOQ, MongoDB
│
├── framework/              ← 횡단 관심사
│   ├── api/                ← ApiResponse, ApiException, ApiAdvice, ApiWebClient
│   ├── security/           ← JWT, Filter, Auth, Handler, AOP
│   ├── cache/              ← Caffeine (Local), Redis (Remote)
│   ├── storage/            ← Direct / Pre-signed Upload (Local, S3)
│   ├── jpa/                ← BaseEntity, Validatable
│   └── util/               ← TimeUtil, throwIf, throwUnless
│
├── infra/                  ← 인프라 서비스 (Redis, Kafka, Slack, MongoDB)
├── cloud/                  ← 클라우드 벤더 (AWS S3, NCP SMS)
│
└── rules/                  ← 계층 무관 공통 규칙
    ├── db.md               ← RDB DDL 네이밍 (테이블, 컬럼, 인덱스)
    ├── mongodb.md          ← MongoDB 네이밍 (컬렉션, 필드, 인덱스)
    ├── code-style.md       ← Kotlin 코드 스타일
    ├── dependency.md       ← 의존 방향 규칙
    ├── build.md            ← Gradle buildSrc, *Libs.kt
    ├── resources.md        ← resources 구조, Flyway, Seed
    ├── change-scope.md     ← 커밋 범위, fix/refactor/feat 분리
    ├── gitignore.md        ← .gitignore 템플릿
    ├── test.md             ← 계층별 테스트 선택과 작성 기준
    └── workflow.md         ← 구현, 안정성, 검증 및 코드 리뷰
```

## Kotlin Spring 프로젝트에서 사용하기

컨벤션 저장소를 팀에서 정한 경로에 체크아웃한다. 대상 프로젝트의 `AGENTS.md`(Codex) 또는 `CLAUDE.md`(Claude Code)에 아래 지침을 추가한다. 경로는 에이전트가 접근할 수 있는 실제 경로로 바꾼다. 팀 공용 지침에는 저장소 내부 상대 경로를 사용하면 체크아웃 위치가 달라도 같은 지침을 쓸 수 있다.

```markdown
Kotlin + Spring Boot 구현, 테스트 및 리뷰 시 <컨벤션 저장소 경로>/SKILL.md를 읽는다.
상세 문서 경로는 SKILL.md가 있는 디렉터리를 기준으로 한다.
이 프로젝트에 명시된 규칙을 우선 적용한다.
```

컨벤션 작업 순서와 리뷰 기준은 [구현 · 검증 · 코드 리뷰](rules/workflow.md), 계층별 테스트 선택은 [테스트 공통 규칙](rules/test.md)에서 확인할 수 있다.

운영 경계가 바뀌는 작업에는 [동시성 제어](rules/concurrency.md), [외부 API 장애 대응](framework/api/client/resilience.md), [REST · SSE · WebSocket](framework/api/transport.md)을 적용한다.

### Claude Code 스킬로 사용하기

이 저장소는 [Claude Code](https://claude.com/claude-code) 스킬로 사용할 수 있다.

```bash
# clone
git clone git@github.com:{owner}/kotlin-spring-convention.git ~/kotlin-spring-convention

# symlink 등록
ln -s ~/kotlin-spring-convention ~/.claude/skills/kotlin-spring-convention
```

등록한 뒤 Claude Code에서 `/kotlin-spring-convention`으로 직접 호출할 수 있다.
