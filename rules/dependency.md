# rules/dependency — 의존성 규칙

계층 무관하게 모든 코드에 적용.

---

## 핵심 원칙

**구현체가 아닌 인터페이스(포트)에 의존한다.**

```kotlin
// ✅ 포트 인터페이스 의존
class FooEventHandler(
    private val commandPort: FooCommandPort,       // interface
    private val publisher: FooPublisher,           // interface
)

// ❌ 구현체 직접 의존
class FooEventHandler(
    private val commandAdapter: FooCommandAdapter, // 구현체
    private val publishAdapter: FooPublishAdapter, // 구현체
)
```

---

## 계층 의존 규칙

| 출발 계층 | 참조 가능한 아키텍처 계층 |
|---|---|
| Adapter | Application, Domain |
| Application | Application, Domain |
| Domain | Domain |

위 표는 컴파일 시점의 애플리케이션 코드 의존 방향이다. Domain은 Spring, JPA, jOOQ 같은 프레임워크·인프라 타입을 참조하지 않는다. Application은 트랜잭션 등 프로젝트에서 허용하는 Spring 기능을 사용할 수 있으며 영속성 구현과 외부 SDK는 출력 어댑터에 둔다.

- 입력 어댑터는 비즈니스 요청을 입력 포트에 전달한다. 기존 코드에서 출력 포트를 직접 호출하는 경우에는 유스케이스의 정책·권한·트랜잭션을 우회하는지 확인한다.
- 출력 어댑터는 Application의 출력 포트를 구현하고 필요한 Domain 타입과 인프라 클라이언트를 사용한다. 별개 어댑터 구현체 간 직접 참조는 금지한다.
- ArchUnit을 쓰는 대상 프로젝트는 실제 패키지명 기준으로 Domain의 외부 계층 참조, Application의 Adapter 참조, 입력·출력 어댑터 간 직접 참조를 CI에서 검사한다. 패키지 규칙에 일치하는 클래스가 있는지도 확인한다. [ArchUnit 가이드](https://www.archunit.org/userguide/html/000_Index.html)

---

## 코드 의존 방향

```
adapter/input        → application/ports/input
application/service  → application/ports/input (구현)
application/service  → domain, application/ports/output
adapter/output       → application/ports/output (구현)
adapter/output       → infrastructure (JPA, jOOQ, Kafka producer 등)
```

실행 시 Spring이 출력 포트에 어댑터 구현체를 주입한다. 호출 흐름은 서비스에서 어댑터로 이어지고, 코드 의존은 서비스와 어댑터에서 포트로 향한다. 어댑터 간 협력이 필요하면 포트 인터페이스를 사용한다.
