# framework/api/client — ApiWebClient

외부 API 호출 전용 WebClient 래퍼. HTTP 오류는 `WebClientResponseException`으로 전달한다. Gateway가 상태와 헤더를 읽어 업무 결과로 매핑한다.

## ApiWebClient (snake_case 응답)

```kotlin
@Service
class ApiWebClient(
    @Qualifier("webClient") private val webClient: WebClient,
) {
    fun <T> getRequest(
        url: String,
        headers: Consumer<HttpHeaders>,
        responseType: ParameterizedTypeReference<T>,
    ): T? =
        webClient.get()
            .uri(url)
            .headers(headers)
            .accept(MediaType.APPLICATION_JSON)
            .retrieve()
            .bodyToMono(responseType)
            .timeout(Duration.ofSeconds(3))
            .block()

    fun <T> getRequest(
        url: String,
        headers: Consumer<HttpHeaders>,
        responseType: Class<T>,
    ): T? =
        getRequest(url, headers, ParameterizedTypeReference.forType<T>(responseType))

    fun <BODY : Any, T> postRequest(
        url: String,
        headers: Consumer<HttpHeaders>,
        body: BODY,
        responseType: Class<T>,
    ): T? =
        webClient.post()
            .uri(url)
            .headers(headers)
            .contentType(MediaType.APPLICATION_JSON)
            .bodyValue(body)
            .retrieve()
            .bodyToMono(responseType)
            .timeout(Duration.ofSeconds(3))
            .block()
}
```

## ApiWebClientCamelCase (camelCase 응답)

외부 API 응답이 camelCase 일 때 사용. `@Qualifier("camelCaseWebClient")` 로 별도 ObjectMapper 주입.

```kotlin
@Service
class ApiWebClientCamelCase(
    @Qualifier("camelCaseWebClient") private val webClient: WebClient,
) {
    // ApiWebClient 와 동일한 메서드 구조
    // camelCase ObjectMapper 를 사용하는 WebClient 빈 주입
}
```

## WebClient 빈 설정

```kotlin
@Configuration
class WebClientConfig(
    private val objectMapper: ObjectMapper,
) {
    private fun clientConnector(): ReactorClientHttpConnector =
        ReactorClientHttpConnector(
            HttpClient.create()
                .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 1_000)
                .responseTimeout(Duration.ofSeconds(2)),
        )

    @Bean
    fun webClient(): WebClient =
        WebClient.builder()
            .clientConnector(clientConnector())
            .codecs { it.defaultCodecs().jackson2JsonDecoder(Jackson2JsonDecoder(objectMapper)) }
            .build()

    // camelCase 전용 — 외부 API 응답이 camelCase 인 경우
    @Bean("camelCaseWebClient")
    fun camelCaseWebClient(): WebClient =
        WebClient.builder()
            .clientConnector(clientConnector())
            .codecs {
                it.defaultCodecs().jackson2JsonDecoder(
                    Jackson2JsonDecoder(ObjectMapper().apply { propertyNamingStrategy = PropertyNamingStrategies.LOWER_CAMEL_CASE })
                )
            }
            .build()
}
```

## 규칙

- WebClient를 사용하는 연동은 `ApiWebClient` 래퍼로 공통 설정을 적용한다. 프로젝트가 `RestClient`를 표준으로 사용하면 동일한 제한 시간과 실패 분류를 적용한다.
- 시간 제한, 재시도, 서킷브레이커 기준은 [외부 API 장애 대응](resilience.md)을 따른다.
- Gateway에서 HTTP 상태와 `Retry-After`를 해석한다. 오류 응답 객체나 본문을 그대로 로깅하지 않는다. 예제 시간은 호출 1회의 값이며, 재시도를 적용할 때는 백오프를 포함한 전체 작업의 기한을 별도로 적용한다.
- 기본 응답: snake_case → `ApiWebClient`
- camelCase 응답: `ApiWebClientCamelCase`
- `.block()` 사용 — Spring MVC + Virtual Thread 환경에서 블로킹 허용
