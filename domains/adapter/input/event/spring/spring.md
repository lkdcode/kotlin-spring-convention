# adapter/input/event/spring — *EventHandler.kt

Spring ApplicationEventPublisher 로 발행된 이벤트를 수신.
트랜잭션과 연동되므로 커밋 후 실행 권장.

```kotlin
@Component
class FooEventHandler(
    private val someUsecase: SomeUsecase,
) {
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    fun on(
        event: FooCreatedEvent,
    ) {
        someUsecase.execute(event.fooId)
    }
}
```

## @TransactionalEventListener vs @EventListener

| | `@TransactionalEventListener` | `@EventListener` |
|---|---|---|
| 실행 시점 | 트랜잭션 커밋 후 | 이벤트 발행 즉시 |
| 발행 트랜잭션 롤백 | AFTER_COMMIT 리스너는 실행되지 않음 | 이미 호출된 리스너의 외부 부수 효과는 남을 수 있음 |
| 사용 시점 | DB 커밋이 보장되어야 할 때 | 트랜잭션 무관한 처리 |

## 공통 규칙 (event 계층 전체)

- 비즈니스 로직 직접 작성 금지
- UseCase(interface) 만 호출 — event 전용 UseCase 가 없으면 생성
- 트랜잭션은 UseCase 에서만 처리
- 포트 인터페이스에만 의존 — 구현체 직접 import 금지 (`rules/dependency.md` 참조)

## Spring Event 규칙

- 클래스명: `*EventHandler`
- `@TransactionalEventListener(phase = AFTER_COMMIT)` 권장
- 발행 시 트랜잭션이 없으면 기본적으로 리스너가 실행되지 않는다.
- 커밋 이후 유스케이스가 DB에 쓰면 별도 Spring 빈의 공개 서비스 진입점에서 `@Transactional(propagation = Propagation.REQUIRES_NEW)`로 새 트랜잭션을 연다. 후속 실패는 별도 재처리 또는 보상 정책으로 다룬다.
- 프로세스 중단 후에도 전달해야 하는 이벤트는 원래 DB 변경과 같은 트랜잭션에서 outbox 레코드를 기록한다. [Spring 트랜잭션 이벤트](https://docs.spring.io/spring-framework/docs/6.2.6/javadoc-api/org/springframework/transaction/event/TransactionalEventListener.html)
