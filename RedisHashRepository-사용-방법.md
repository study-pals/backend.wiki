# 0. 정보
- Issue #88 
- create and implement from 2025-06-25
- first create by Sang Hyeok(unikal1)

# 1. 지원하는 기능
JPA 스타일의 redis HASH 자료구조에 대응하는 entity , repository 를 간편하게 등록하고 사용할 수 있도록 하였습니다. 사용 예시는 다음고 ㅏ같습니다.

## 1.1 annotation
###  `@EnableRedisHashRepositories`
redis hash repository 를 자동으로 빈에 등록하도록 설정하는 어노테이션입니다. config 클래스 등에 자리합니다.

```java
@EnableRedisHashRepositories(basePackageClasses = {
        Example.class
})
```

`RedisRepositoryRegistar` 에 의해 빈에 레포지토리를 등록합니다.
### `@RedisHashEntity` 
redis hash 자료구조와 대응하는 엔티티 객체에 선언됩니다. 

### `@RedisId`
`@RedisHashEntity` 어노테이션이 붙은 엔티티의 hash key 를 설정합니다. 대부분 String 이며 Long, Integer 도 지원은 하나 추천하지 않습니다.

### `@RedisHashMapField`
`@RedisHashEntity` 어노테이션이 붙은 엔티티는 여러 필드(String, Long, Integer 등) 와 하나의 Map<?, ?> 을 가질 수 있습니다. 해당 어노테이션은 Map 자료구조에 붙임으로서, 해당 필드는 필드의 이름과 그 값을 매칭하는게 아닌 map 의 key-value 쌍을 그대로 저장한다는 의미입니다. 
```java
@RedisHashMapField
private Map<Long, String> userMessageMap;
```

### `@Expires`
`@RedisHashEntity` 와 같이 엔티티에 대해 선언하는 어노테이션입니다. 해당 자료구조의 TTL을 설정합니다.
```java
@Expires(value = 10, unit = TimUnit.HOURS)
@RedisHashEntity
public class SomeExampleHashEntity {
}
```

## 2.repository
실제 사용 예시는 다음과 같습니다.
```java
@Repository
public interface SomeHashEntityRepository extends RedisHashRepository<E, K> {

    @LuaQuery(value = """
        some lua script string replace
    """,
    resultType = List.class)
    List<String> runLuaScript(List<K> keys, List<String> args);
}
```
잘 구성된 엔티티에 대해 레포지토리를 만듭니다. 기본적으로 다음과 같음 메서드를 지원합니다. 
E 는 엔티티, K 는 key 의 타입입니다.

### `void save(E entity)`
저장

### `E findById(K id)`
해시 키에 대한 조회

### `void delete(K id)`
 해시 키에 대한 삭제

### 'boolean existById(K id)`
해시 키에 대한 존재 여부 반환

### custom lua script
`@LuaQuery` 어노테이션을 통하여 커스텀 메서드를 생성할 수 있습니다. 반환 타입에 대해 어노테이션에 명시 및 ,
그 인자에 대해 다음과 같은 순서를 가집니다.
1. key 리스트 - List<String> only
2. argv (기타 인자 리스트) List<Object> (extends List<String>, List<Long>...)

## 3. entity
예시 코드는 다음과 같습니다.
```java
@ReisHashEntity
@Expires(value = 24)
@AllArgsConscturctor //필수
public class Entity {

    @RedisId
    private String key;

    private String field1;
    private int field2;
    private Long field3;

    @RedisHashMapField
    private Map<Long, String> mapField4;
}
```

만약 다음과 같이 생성되고 저장된다면
```java
Entity entity = new Entity(
    "test_key", "value1", 2, 3L, Map.of(4, "value4", 5, "value5", 6, "value6");
entityRepository.save(entity);
```
redis 에는 다음과 같이 저장됩니다.

Key -> test_key 에 대해 <br>
TTL = 24시간
| Field     | Value   |
|-----------|---------|
| f:field1  | value1  |
| f:field2  | 2       |
| f:field3  | 3       |
| 4         | value4  |
| 5         | value5  |
| 6         | value6  |
- f: 는 해당 값이 map 이 아닌 일반 필드에 바인딩 됨을 의미합니다. 
