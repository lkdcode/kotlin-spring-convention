# adapter/output/command — *CommandAdapter.kt

아래 예제는 생성·수정·삭제 메서드를 구현하는 발췌다. 일괄 작업은 대상 프로젝트의 CommandPort 계약에 따라 구현한다.

## 단순 쓰기 — JPA

```kotlin
@Service
class FooCommandAdapter(
    private val repository: FooJpaRepository,
    private val mapper: FooCommandMapper,
) : FooCommandPort {

    override fun create(model: CreateFooModel): FooId {
        val entity = repository.save(mapper.convert(model))
        return FooId(requireNotNull(entity.id))
    }

    override fun update(id: FooId, model: UpdateFooModel) {
        repository.loadById(id.value).update(model)
    }

    override fun delete(id: FooId) {
        repository.loadById(id.value).delete()
    }
}
```

## 복잡한 쓰기 — jOOQ

아래 벌크 메서드는 어댑터 내부 구현의 예시다. 유스케이스에서 호출할 작업은 출력 포트에 선언한다. JPA와 같은 행을 변경할 때는 flush 시점과 영속성 컨텍스트의 갱신, 버전·감사 필드 반영 여부를 확인한다.

```kotlin
@Service
class FooCommandAdapter(
    private val repository: FooJpaRepository,
    private val mapper: FooCommandMapper,
    private val dsl: DSLContext,
) : FooCommandPort {

    // 단순 저장 — JPA + Mapper
    override fun create(model: CreateFooModel): FooId {
        val entity = repository.save(mapper.convert(model))
        return FooId(requireNotNull(entity.id))
    }

    // 벌크 UPDATE — jOOQ
    fun bulkUpdateStatus(ids: List<Long>, status: String) {
        dsl.update(FOO)
            .set(FOO.STATUS, status)
            .set(FOO.UPDATED_AT, LocalDateTime.now())
            .where(FOO.ID.`in`(ids))
            .execute()
    }

    // 조건부 벌크 DELETE — jOOQ
    fun deleteByCondition(createdBefore: LocalDateTime) {
        dsl.deleteFrom(FOO)
            .where(FOO.CREATED_AT.lt(createdBefore))
            .and(FOO.STATUS.eq("INACTIVE"))
            .execute()
    }

    companion object {
        val FOO = Tables.MST_FOO
    }
}
```

## mapper/*CommandMapper.kt

```kotlin
@Service
class FooCommandMapper {
    fun convert(model: CreateFooModel): FooJpaEntity =
        FooJpaEntity(
            name = model.name,
            code = model.code,
            description = model.description,
        )
}
```

## 규칙
- 단순 저장/수정/삭제 → JPA (`repository.save`, `loadById().update()`)
- 벌크 연산, 복잡한 조건 → jOOQ `DSLContext`
- JPA 와 jOOQ 혼용 시 같은 Adapter 클래스 안에서 목적별로 분리
- jOOQ 테이블 상수는 `companion object` 에 선언
- **Model → JPA Entity 변환은 반드시 `*CommandMapper` 를 통해서** — 직접 생성 금지

## Mapper 규칙
- 위치: `adapter/output/command/mapper/*CommandMapper.kt`
- 클래스명: `*CommandMapper` — 예: `FooCommandMapper`
- 어노테이션: `@Service`
- 역할: application model → JPA Entity 변환만 — 비즈니스 로직 금지
