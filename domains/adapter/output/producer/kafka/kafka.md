# adapter/output/producer/kafka — *ProducerAdapter.kt

포트: `application/ports/output/producer/`
Kafka 토픽으로 이벤트 발행.

```kotlin
@Component
class FooProducerAdapter(
    private val kafkaProducer: KafkaProducer,
) : FooProducer {

    override fun produce(
        key: String,
        message: FooMessage,
    ) {
        kafkaProducer.publish(KafkaEventModel.of(KafkaTopic.FOO_TOPIC, key, message))
            .whenComplete { _, failure ->
                if (failure != null) logKafkaPublishFailure(failure)
            }
    }
}
```

## 규칙

- Topic 상수는 `KafkaTopic` 에 선언
- 위 예제는 실패를 관측하는 best-effort 발행이다. `logKafkaPublishFailure`에서 실패 로그와 지표를 기록하며, `produce` 반환은 브로커의 전송 확인을 뜻하지 않는다.
- 업무 데이터 변경과 함께 전달을 보장해야 하면 같은 DB 트랜잭션에서 outbox 레코드를 생성한다. 발행 작업자는 브로커 확인 후 발행 상태를 갱신한다. 확인 후 상태 갱신 전에 중단되면 재전송될 수 있으므로 이벤트 ID에 기반해 소비를 멱등하게 처리한다.
- 포트 인터페이스에만 의존 (`rules/dependency.md` 참조)
