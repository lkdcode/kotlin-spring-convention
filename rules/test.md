# rules/test — 테스트 공통 규칙

---

## 테스트 스택

| 항목 | 기술 |
|---|---|
| 테스트 프레임워크 | 단위: Kotest (DescribeSpec, BehaviorSpec), 어댑터 통합: JUnit 5 |
| Assertion | Kotest Matchers (`shouldBe`, `shouldNotBe`) |
| Mocking | MockK (`mockk`, `every`, `verify`) |
| 테스트 데이터 | FixtureMonkey + Factory 패턴 |
| 통합 테스트 | Testcontainers (PostgreSQL, MongoDB, Redis) |
| 빌드 의존성 | `TestLibs.kt` (buildSrc) |

---

## 테스트 메서드 네이밍

**한글 백틱 BDD** — `describe` → `context` → `it`

```kotlin
class FooCommandServiceTest : DescribeSpec({

    describe("`execute` 메서드는") {
        context("유효한 CreateFooModel 이 전달되면") {
            it("Foo 를 생성할 것이다") {
                // ...
            }
        }

        context("중복된 코드가 존재하면") {
            it("ApiException 을 던질 것이다") {
                // ...
            }
        }
    }
})
```

---

## 테스트 데이터 — FixtureMonkey + Factory

### FixtureMonkeyConfig

```kotlin
@TestConfiguration
class FixtureMonkeyConfig {

    companion object {
        private val KOTLIN_FIXTURE_MONKEY: FixtureMonkey = FixtureMonkey.builder()
            .plugin(KotlinPlugin())
            .build()

        fun <T> giveMeOne(type: Class<T>): T = KOTLIN_FIXTURE_MONKEY.giveMeOne(type)
    }
}
```

### Factory 패턴

테스트 데이터 구성이 반복되면 `*Factory.kt`를 사용한다. 한 곳에서만 사용하는 값이나 실패 조건을 드러내는 작은 입력은 테스트에 직접 선언한다.

```kotlin
class CreateFooModelFactory {

    companion object {
        fun create(
            name: String? = null,
            code: String? = null,
            description: String? = null,
        ): CreateFooModel {
            val base = FixtureMonkeyConfig.giveMeOne(CreateFooModel::class.java)

            return base.copy(
                name = name ?: base.name,
                code = code ?: base.code,
                description = description ?: base.description,
            )
        }
    }
}
```

### Factory 위치

```
src/test/kotlin/.../domains/foo/
├── domain/model/factory/
│   └── CreateFooModelFactory.kt       ← Domain Model Factory
├── adapter/out/infrastructure/jpa/entity/factory/
│   └── FooJpaEntityFactory.kt         ← Entity Factory
```

### Factory 규칙

- `companion object` 에 정적 팩토리 메서드
- 모든 파라미터 nullable + 기본값 null
- `FixtureMonkeyConfig.giveMeOne()`으로 기본 값을 채우고, 결과에 영향을 주는 입력은 테스트에서 명시한다.
- `null` 자체를 검증할 때는 직접 생성하거나 `.copy(field = null)`을 사용한다. 예시 Factory에서 `null` 인자는 기본값 사용을 뜻한다.
- `data class` → `.copy()`, `class` → 생성자 직접 호출
- 특수 케이스는 별도 팩토리 메서드: `createDeleted()`, `createGuest()` 등

---

## Mock 패턴

```kotlin
// 생성
val mockCommandPort = mockk<FooCommandPort>()
val mockValidator = mockk<FooValidator>()

// 설정
every { mockCommandPort.create(any()) } returns 1L
every { mockValidator.validateDuplicate(any()) } just Runs

// 검증
verify(exactly = 1) { mockCommandPort.create(any()) }
verify(exactly = 0) { mockValidator.validateDuplicate(any()) }
```

### Mock 정리

```kotlin
class FooServiceTest : DescribeSpec({

    val mockPort = mockk<FooCommandPort>()

    beforeTest { clearMocks(mockPort) }

    // ...
})
```

---

## Assertion

Kotest Matchers 사용 — JUnit Assertions, AssertJ 사용 금지.

```kotlin
result shouldBe expected
result shouldNotBe null
result.name shouldBe "foo"
list.size shouldBe 3
```

### 예외 검증

```kotlin
val exception = shouldThrow<ApiException> {
    service.execute(model)
}
exception.getApiResponseCode() shouldBe ApiResponseCode.FOO_NOT_FOUND
```

---

## 테스트 분류

| 계층 | 문서 | Spring Context | DB |
|---|---|---|---|
| Domain | `domains/domain/test/test.md` | X | X |
| Application | `domains/application/test/test.md` | X | X |
| Adapter 단위 | `domains/adapter/test/test.md` | X | X (MockK) |
| Adapter 통합 | `domains/adapter/test/test.md` | O | O (Testcontainers) |
| REST API | `domains/adapter/test/test.md` | O (슬라이스) | X |

## 케이스 선택과 재현성

- 도메인 단위 테스트에서는 정책의 정상·경계·거부 조건을 검증한다. 유스케이스 단위 테스트에서는 출력 포트를 대체하고, 반환값과 실패 시 발생하면 안 되는 저장·발행을 검증한다.
- REST 슬라이스에서는 요청 검증, 상태 코드, 응답 및 오류 매핑을 검증한다. 실제 SQL, 마이그레이션, DB 제약, 롤백은 해당 환경을 갖춘 통합 테스트에서 확인한다.
- 테스트는 외부 서비스, 실행 순서, 시스템 시각에 의존하지 않도록 구성한다. 시각에 따라 결과가 바뀌는 경로는 고정 `Clock`을 사용한다. 비동기 검증은 고정 시간만큼 기다리는 방식 대신 타임아웃을 둔 조건 확인을 사용한다.
- 기대 결과는 상태, 응답, 예외 코드 등 관찰 가능한 계약으로 검증한다. 호출 순서나 횟수는 중복 발행 방지처럼 의미 있는 경우에 검증한다.

---

## 규칙 요약

| 항목 | 규칙 |
|---|---|
| 프레임워크 | 단위: Kotest (DescribeSpec, BehaviorSpec), 통합: JUnit 5 |
| Assertion | Kotest Matchers 만 사용 |
| Mocking | MockK |
| 네이밍 | 한글 백틱 BDD |
| 테스트 데이터 | FixtureMonkey + Factory 패턴 |
| Mock 정리 | `beforeTest { clearMocks() }` |
| 통합 테스트 | Testcontainers (H2 사용 금지) |
