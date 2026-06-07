# Gateway Port (외부 동기 연동)

외부 시스템을 **동기 호출**해 결과를 받아오는 출력 포트.

- `publisher` / `notifier` / `producer` 가 **단방향 비동기 발행**이라면,
  `gateway` 는 **호출 → 결과 수신**(동기)이다.
- 예: 제휴 딥링크 생성, OAuth 토큰 교환, 외부 시세/환율 조회.

## 규칙

- **위치**: `domains/<name>/application/ports/output/gateway/`, 인터페이스 이름은 `*Port`.
- **반환**: `sealed interface Outcome` — 성공 / 해당없음 / 불가 등 분기를
  예외가 아닌 **타입**으로 표현한다.
- **절대 throw 하지 않는다.** 타임아웃·세션 끊김·기능 OFF·부적합 입력 등 모든
  외부 실패를 Outcome 의 한 갈래로 돌려준다. 호출부(Service)가 `when` 으로 분기해
  발행/스킵을 결정한다.
- **캡슐화**: 기능 플래그(enabled)·대상 판정·외부 호출·예외→Outcome 변환을
  모두 어댑터 안에서 처리한다. 포트 시그니처엔 외부 기술이 드러나지 않는다.

## 인터페이스

```kotlin
// domains/<name>/application/ports/output/gateway/CoupangDeeplinkPort.kt
interface CoupangDeeplinkPort {
    fun resolve(originalUrl: String): CoupangDeeplinkOutcome
}

sealed interface CoupangDeeplinkOutcome {
    /** 대상 아님 / 기능 OFF — 원본을 그대로 사용. */
    data object NotApplicable : CoupangDeeplinkOutcome
    /** 생성 성공. */
    data class Generated(val deeplink: String) : CoupangDeeplinkOutcome
    /** 외부 실패(타임아웃·세션끊김 등) — 호출부가 skip 여부 결정. */
    data object Unavailable : CoupangDeeplinkOutcome
}
```

## 어댑터

```kotlin
// domains/<name>/adapter/output/gateway/CoupangDeeplinkAdapter.kt
@Component
class CoupangDeeplinkAdapter(
    private val enabled: Boolean,                 // 기능 플래그(@Value, 기본 false)
    private val restClient: RestClient,
) : CoupangDeeplinkPort {

    override fun resolve(originalUrl: String): CoupangDeeplinkOutcome {
        if (!enabled || /* 대상 아님 */ false) return CoupangDeeplinkOutcome.NotApplicable
        return try {
            val deeplink: String? = /* 외부 동기 호출 */ null
            if (!deeplink.isNullOrBlank()) CoupangDeeplinkOutcome.Generated(deeplink)
            else CoupangDeeplinkOutcome.Unavailable
        } catch (e: Exception) {
            // 예외를 전파하지 않고 Outcome 으로 변환한다.
            CoupangDeeplinkOutcome.Unavailable
        }
    }
}
```

## 호출부 (Service)

```kotlin
val affiliateUrl: String? = when (val outcome = coupangDeeplinkPort.resolve(url)) {
    CoupangDeeplinkOutcome.NotApplicable -> null
    is CoupangDeeplinkOutcome.Generated  -> outcome.deeplink
    CoupangDeeplinkOutcome.Unavailable   -> return  // 발행 skip 등 호출부가 결정
}
```

## vs 다른 출력 포트

| 포트 | 방향 | 반환 | throw |
|---|---|---|---|
| `*QueryPort` | 내부 DB 조회 | DTO | — |
| `publisher` / `notifier` / `producer` | 외부 **비동기** 발행 | — | — |
| **`gateway` (`*Port`)** | 외부 **동기** 호출 | sealed `Outcome` | **X** |
