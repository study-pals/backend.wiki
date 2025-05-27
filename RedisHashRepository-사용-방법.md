# 0. 정보
- Issue #88 
- create and implement from 2025-06-25
- first create by Sang Hyeok(unikal1)


# 1. 지원하는 기능
JPA 스타일의 redis HASH 자료구조에 대응하는 entity , repository 를 간편하게 등록하고 사용할 수 있도록 하였습니다. 사용 예시는 다음과 같습니다.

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

## 1.2 repository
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

### `Map<String, String> findHashFieldById(ID hashKey, List<String> fieldKey)`
해시 키와, 내부 필드의 키를 기반으로 하여, 내부 필드 키 - 해당 필드 키에 대한 값 Map 을 반환합니다.

### `void saveMapByID(ID hashKey, Map<String, String> map>)`
해시 키에 대해, 내부 필드에 값을 추가합니다. 단, 이 경우 모두 Map 에 종속됩니다.(실제 엔티티 매핑 시)

### `void deleteMapById(ID hashKey, List<String> fieldKey)`
해시 키에 대해, 내부 필드의 필드 키 리스트를 기반으로, 필드를 삭제합니다.

### custom lua script
`@LuaQuery` 어노테이션을 통하여 커스텀 메서드를 생성할 수 있습니다. 반환 타입에 대해 어노테이션에 명시 및 ,
그 인자에 대해 다음과 같은 순서를 가집니다.
1. key 리스트 - List<String> only
2. argv (기타 인자 리스트) List<Object> (extends List<String>, List<Long>...)

## 1.3 entity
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

---
# 2. 구현
이제 실제 코드 부분을 보겠습니다. 리플렉션, ByteBuddy 등을 사용하여 구현하였습니다.

## 2.1 Entity 메타 데이터 분석
객체를 Hash 자료구조로 변환하기 위해 선행되어야 할 것 중 하나는 객체를 적절한 값으로 변경해야 된다는 점입니다. 즉, 엔티티에 대한 메타데이터를 읽고 정리하는 과정과, entity -> redis hash  /  redis hash -> entity 로의 매핑이 수월하게 일어나야 합니다.

#### `RedisEntityMetadataReader`
이는 엔티티 클래스의 메타데이터를 읽어서 `EntityMeta` 객체를 반환합니다. 내부적으로 캐싱을 하여, 동일한 엔티티에 대한 요청 시 캐싱된 정보를 반환하는 유틸리티 클래스입니다. 내부적으로 static final Map 으로 캐싱을 하여, 동일한 엔티티에 대한 메타데이터 요청 시 캐싱된 정보를 반환합니다. 

- `get(Class<?> type)`
특정 엔티티에 대한 메타데이터 정보 요청 시 반환합니다. 1차적으로 캐시를 확인하고, 없으면 `scan` 을 통해 읽어와 캐시에 저장함과 동시에 반환합니다.

- `scan(Class<?> type)` 
해당 엔티티를 읽어, 메타데이터를 생성합니다.  어노테이션 및 리플렉션을 사용하여 필요한 정보를 가져옵니다. 

---

```java
RedisHashEntity rh = type.getAnnotation(RedisHashEntity.class);
if (rh == null) {
    throw new IllegalArgumentException(type + " missing @RedisHashEntity");
}
```
해당 엔티티에 `@RedisHashEntity` 어노테이션이 존재하는지 검증합니다.

---

```java
String keyPrefix = rh.value().isBlank()
        ? Character.toLowerCase(type.getSimpleName().charAt(0))
                + type.getSimpleName().substring(1)
        : rh.value();
```
`@RedisHashEntity` 어노테이션의 value 필드가 존재한다면, 이를 key 의 prefix로, 아니면 엔티티 이름의 일부를 prefix 로 두기 위한 설정입니다. 다만, 현재는 사용되지 않고 메타 데이터로 넘겨 주기만 합니다.

---

```java
Expires expires = type.getAnnotation(Expires.class);
long ttlValue = expires != null ? expires.value() : -1;
TimeUnit ttlUnit = expires != null ? expires.unit() : TimeUnit.HOURS;
```
TTL에 대한 정보를 `@Expires` 어노테이션으로 부터 가져옵니다.

---

```java
Field idField = null;
Field mapField = null;
List<Field> valueFields = new ArrayList<>();
for (Field f : type.getDeclaredFields()) {
    if (Modifier.isStatic(f.getModifiers()) || f.isSynthetic()) continue;
    if (f.isAnnotationPresent(RedisId.class)) {
        if (idField != null) {
            throw new IllegalArgumentException(type + " has multiple @RedisId");
        }
        idField = f;
    } else if (f.isAnnotationPresent(RedisHashMapField.class)) {
        if (mapField != null) {
            throw new IllegalArgumentException(type + " has multiple @RedisHashMapField");
        }
        if (!Map.class.isAssignableFrom(f.getType())) {
            throw new IllegalArgumentException("@RedisHashMapField field '" + f.getName() + "' must be map");
        }
        mapField = f;
    } else {
        if (!isAllowedType(f.getType()))
            throw new IllegalStateException("Unsupported field type: " + f.getType());
        valueFields.add(f);
    }
}
```
해당 엔티티의 필드를 읽어오고, 분리하여 저장합니다. `Class` 의`getDeclaredFields` 는 각 필드의 배열을 반환합니다. 
- static 필드 , 합성 필드(람다 캡쳐 변수, 익명 클래스 동적 생성 필드 등)의 경우 매핑을 멈춥니다.
- 만약 `@RedisId` 어노테이션이 붙어 있다면 `idField` 에 넣습니다. 단, 이미 존재하는 경우 중복된 아이디가 존재한다는 예외를 던집니다.
- 만약 `@RedisHashMapField` 어노테이션이 붙어 있다면, `mapField` 에 해당 필드를 넣습니다. 이때, 중복된 mapField가 존재하는지 여부와, 실제로 Map 타입이 맞는지를 검사합니다.
- 그 외엔 일반 필드이므로, `isAllowedType` 을 통해 지원하는 타입인지 검사한 뒤 `valueFields` 리스트에 넣습니다.
- 만약 최종적으로 idField 가 null 인 경우, id 필드가 없으므로 예외를 던집니다. 

---

```java
MethodHandles.Lookup lookup = MethodHandles.lookup();
try {
    MethodHandle idGetter, idSetter;
    idField.setAccessible(true);
    idGetter = lookup.unreflectGetter(idField);
    idSetter = lookup.unreflectSetter(idField);
    Map<Field, MethodHandle> getters = new HashMap<>();
    Map<Field, MethodHandle> setters = new HashMap<>();
    for (Field f : valueFields) {
        f.setAccessible(true);
        getters.put(f, lookup.unreflectGetter(f));
        setters.put(f, lookup.unreflectSetter(f));
    }
    if (mapField != null) {
        mapField.setAccessible(true);
        getters.put(mapField, lookup.unreflectGetter(mapField));
        setters.put(mapField, lookup.unreflectSetter(mapField));
    }
    return new EntityMeta(
            type,
            keyPrefix,
            ttlValue,
            ttlUnit,
            idField,
            idGetter,
            idSetter,
            List.copyOf(valueFields),
            mapField,
            Map.copyOf(getters),
            Map.copyOf(setters));
} catch (IllegalAccessException iae) {
    throw new RuntimeException("MethodHandle init failed for " + type, iae);
}
```
각 필드에 대한 methodHandle 을 제공합니다. 이를 동해 각 필드의 getter 와 setter 를 준비하여 쉽게 사용 가능하도록 캐시화 합니다. 
(MethodHandles 내부 구조를 확인해보려 했으나 7000줄...)
- setAccessible 은 private 필드라도 접근 가능하도록 만들어줍니다.
- lookup.unreflectGetter 및 lookup.unreflectSetter 는 해당 필드에 대한 getter, setter method handle 를 제공합니다.
- idField, 일반 field, mapField에 대한 각각의 getter, setter 메서드 핸들러를 제공합니다. 
- 이후 만들어진 정보들을 EntityMeta 에 넣어서 반환합니다.
- EntityMeta는 다음과 같습니다.
```java
public record EntityMeta(
        Class<?> type,
        String keyPrefix,
        long ttlValue,
        TimeUnit ttlUnit,
        Field idField,
        MethodHandle idGetter,
        MethodHandle idSetter,
        List<Field> valueFields,
        Field mapField,
        Map<Field, MethodHandle> getters,
        Map<Field, MethodHandle> setters) {}
```

#### `RedisEntityMapper`
entity -> redis hash / redis hash -> entity 로의 변환을 담당하는 유틸리티 클래스입니다. 
- `toHash` 
해당 엔티티 객체와, 그에 따른 EntityMeta 를 받아, Map<String ,String> 구조로 바꿉니다. 

---

```java
for (Field f : m.valueFields()) {
    Object val = m.getters().get(f).invoke(entity);
    if (val != null) {
        map.put(FIELD_PREFIX + f.getName(), String.valueOf(val));
    }
}
```
- valueField에 저장된 각 필드에 대해, getter로 제공된 `MethodHandles` 에 대하여 그 실제 값을 가져옵니다.
- MethodHandle.get(field).invoke(entity) 는, 해당 entity 의 Field 에 대한 실제 값을 가져옵니다.
- 이렇게 가져온 값을, string 으로 변환 및 prefix 로 "f:"를 붙여서 map 에 저장합니다.

---

```java
if (m.mapField() != null) {
    Field mf = m.mapField();
    Object raw = m.getters().get(mf).invoke(entity);
    if (raw != null) {
        Map<?, ?> src = (Map<?, ?>) raw;
        src.forEach((k, v) -> {
            if (k != null && v != null) {
                map.put(String.valueOf(k), String.valueOf(v));
            }
        });
    }
}
```
- mapField를 위와 같은 방식으로 가져옵니다.  Map 안의 key - value 쌍을 String 으로 변환하여 map 에 저장합니다.

---

- `fromHash`
Map 타입으로 들어온 hash 값을 EntityMeta 를 사용하여 엔티티에 매핑합니다. 작동 원리는 위와 비슷합니다. 

---
## 2.2 RedisHashRepository 생성 및 등록 
처음에는 ByteBuddy 를 사용하여 동적 바이트코드  기반 클래스를 구현하여 프록시 객체를 만들고, 이를 빈에 등록하려고 했습니다. 따라서 이를 위해 구현까지 하고 작동 테스트까지 마쳤으나, JPA 내부에서 어떤 식으로 repository 를 스캔 - 프록시 객체 구현하는지 뜯어보고서는 이와 유사한 방식으로 하기로 했습니다. 

전체적으로 다음과 같은 흐름으로 동작합니다.
1. `@EnableRedisHashRepositories` 에서 베이스 패키지 클래스 정보를 입력 받습니다.  내부적으로 `RedisHashRepositoriesRegistrar` 메서드를 Import 해옵니다.
2. `RedisHashRepositoriesRegistrar` 에서 `registerBeanDefinitions` 메서드를 통해 레포지토리 클래스를 가져다가 빈에 등록합니다. 다만, 해당 빈의 생성을 `RedisHashRepostoryFactoryBean` 에 위임합니다.
3. `RedisHashRepositoryFactoryBean` 은 `RepositoryFactoryBeanSupport` 를 상속받아, 해당 빈 팩토리의 생성을 spring-data 에게 위임합니다. 이 과정에서 주입시 필요한 빈과 레포지토리 정보를 넘깁니다. 이때, 해당 support 에, 실제 팩토리 객체 `RedisHashRepositoryFactory` 를 넘깁니다. 
4. `RedisHashRepositoryFactory` 는 `RepositoryFactorySupport` 를 상속받아, 실질적인 빈 생성을 spring-data 에게 위임합니다. 이 과정에서 구현에 필요한 정보를 넘깁니다. 

이제 실제 코드를 바탕으로 그 구현 흐름을 보이겟습니다.

#### `@EnableRedisHashRepositories`
```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Import(RedisHashRepositoriesRegistrar.class)
public @interface EnableRedisHashRepositories {

    Class<?>[] basePackageClasses() default {};
}
```
- class 배열을 받습니다. `RedisHashRepositoriesRegistrar` 을 import 해옵니다. configuration 클래스 등에 사용됩니다.

---

#### `RedisHashRepositoriesRegistrar`

빈에 등록할 객체를 가져와, 빈의 생성을 팩토리 클래스로 위임하고, 만들어진 빈 정의를 등록합니다.

```java
        AnnotationAttributes attr = AnnotationAttributes.fromMap(
                importingClassMetadata.getAnnotationAttributes(
                        EnableRedisHashRepositories.class.getName(), false));
        assert attr != null;

        Class<?>[] targetRepoInterfaces = attr.getClassArray("basePackageClasses");
```
- target이 될 클래스(RedisHashRepository를 상속받은 인터페이스 들)의 정보를 어노테이션으로부터 가져옵니다.
- `getAnnotationAttributes` 의 2번째 인자인 false 는 이렇게 가져온 클래스 속성을 문자열로 변환할 것인지에 대한 변수입니다.

---

```java
BeanDefinitionBuilder builder = BeanDefinitionBuilder
        .genericBeanDefinition(RedisHashRepositoryFactoryBean.class)
        .addConstructorArgValue(repoIface)
        .addConstructorArgReference("redisTemplate");
}
```
- 타겟 인터페이스에 대하여, 팩토리 빈에게 빈 생성을 위임합니다. 
- `genericBeanDefinition` 은 일반 빈의 정의를 해당 객체에게 맞긴다는 의미입니다.
- `addConstructorArgValue` 는 해당 팩토리 빈의 생성자에 첫번째 인자를 일반 객체로 채워 넣습니다.
- `addConstructorArgReference` 는 해당 팩토리 빈의 생성자에 두번째 인자를 빈 컨테이너에서 해당 이름을 가진 빈을 가져와 채워 넣습니다.

---

```java
 GenericBeanDefinition def = (GenericBeanDefinition) builder.getRawBeanDefinition();
 def.setAutowireCandidate(true);
 def.setAttribute(FactoryBean.OBJECT_TYPE_ATTRIBUTE, repoIface);
```
- 첫번째 줄 : GenericBeanDefinition에 직접 접근하여 추가 메타데이터를 설정하기 위한 정의
- 두번째 줄 : 해당 빈이 `@Autowired` 의 대상이 될 수 있음을 표시 ( 명시적 저장 / 생략 가능할 수도?)
- 세번째 줄 : 만들어질 프록시 객체의 타입 속성을 알림

---

```java
registry.registerBeanDefinition(repoIface.getName(), def);
```
- 실제 빈 컨테이너에 Bean 의 정의를 등록합니다. 이후 내부적으로 팩토리 클래스가 실행되어 만들어진 프록시 객체가 "실제" 빈을 등록합니다.

---

#### `RedisHashRepositoryFactoryBean`
```java
public class RedisHashRepositoryFactoryBean<S, ID,
        T extends Repository<S, ID>>
        extends RepositoryFactoryBeanSupport<T, S, ID> {
```
- `RepositoryFactoryBeanSupport` 를 상속받습니다. 해당 부모 클래스는 주어진 팩토리 클래스 등을 가지고 팩토리 빈을 만듭니다. 해당 객체의 역할은 `RepositoryFactoryBeanSupport` 에게 `RepositoryFactorySupport` 를 상속한 `RedisHashRepositoryFactorySupport` 와, 프록시 객체의 바탕이 될 객체 정보, 만들어진 빈에 등록할 Bean 객체를 제공하는 것입니다.
- `RepositoryFactoryBeanSupport` 는 내부적으로 `createRepositoryFactory` 추상 메서드를 실행하여 `BeanFactory` 를 생성합니다.

---

#### `RedisHashRepositoryFactory`
실제 빈을 생성하는 팩토리 클래스입니다. `RepositoryFactorySupport` 를 상속받아, 레포지토리 베이스 클래스, 엔티티 정보, 인터페이스 정보 등을 설정하고 반환하는 메서드를 오버라이드하여 정의합니다.

---

```java
@Override
protected Class<?> getRepositoryBaseClass(RepositoryMetadata metadata) {
    return SimpleRedisHashRepository.class;
}
```
- 해당 레포지토리를 기반으로 하여, 추상 클래스의 베이스가 되는 클래스를 반환합니다. 
- 내부적으로 `getTargetRepositoryViaReflection` 메서드를 통해, 해당 베이스 클래스를 기반으로 클래스를 생성합니다.

---

```java
@Override
public <T, ID> EntityInformation<T, ID> getEntityInformation(Class<T> domainClass) {
    EntityMeta entityMeta = RedisEntityMetadataReader.get(domainClass);
    return new RedisHashEntityInformation<>(domainClass, entityMeta);
}
```
- 엔티티로부터 정보를 추출하여 `EntityMeta` 인스턴스를 생성하고 이를 기반으로, `AbstractEntityInformation<T, ID>` 를 상속받는 `RedisHashEntityInformation` 클래스를 생성합니다.
- 해당 객체는 ID 와 ID type 을 반환하는 메서드를 오버라이드하여 정의하였습니다. 

---

```java
@Override
protected Object getTargetRepository(RepositoryInformation metadata) {
    Class<?> entityType = metadata.getDomainType();
    EntityMeta em = RedisEntityMetadataReader.get(entityType);
    return new SimpleRedisHashRepository<>(tpl, em);
}
```
- 엔티티와, 프록시 객체의 베이스 클래스, 이에 필요한 빈 객체를 주입하여, 프록시 객체를 생성하고 반환합니다. 

---

```java
    @Override
    protected Optional<QueryLookupStrategy> getQueryLookupStrategy(QueryLookupStrategy.Key key, ValueExpressionDelegate valueExpressionDelegate) {
        return Optional.of((method, md, proj, named) -> new RedisLuaQuery(tpl, method, md, proj));
    }
```
- 특정 어노테이션에 대한 커스텀 메서드 생성을 지원합니다. spring -data에서 지원하는 커스텀 메서드 기능이며, 이는 `RedisLuaQuery` 에서 정의합니다.
- 기능이 불안정할 수 있습니다.

---

#### RedisLuaQeury
- `RepositoryQuery` 를 상속받으며, 실제 작동에 대한 정의를 담은 메서드 execute, 실제 쿼리 메서드를 반환하는 getQueryMethod 를 오버라이드하여 정의합니다.

---

```java
RedisLuaQuery(RedisTemplate<String,String> template,
              Method method,
              RepositoryMetadata metadata,
              ProjectionFactory factory) {
    this.template = template;
    this.queryMethod = new QueryMethod(method, metadata, factory);
    LuaQuery ann = method.getAnnotation(LuaQuery.class);
    this.script = new DefaultRedisScript<>(ann.value(), ann.resultType());
}
```
- `@LuaQuery` 어노테이션으로부터 스크립트와, 인자(result type) 을 받아 저장합니다.
- `RedisTemplate` 을 받아 저장합니다.
- Method 와 queryMethod 는 어노테이션 추출 -> spring - data 에서 사용하는 QueryMethod로 래핑 -> 이를 반환

---

```java
@Override
public Object execute(Object[] args) {
    String hashKey = (String) args[0];
    List<?> fieldKeys = (List<?>) args[1];
    return template.execute(script, List.of(hashKey), fieldKeys.toArray());
}
```
- 실제 스크립트를 기반으로 어떤 방식으로 작동할 것인지에 대한 메서드입니다. LuaQuery 기반 메서드는 실행될 시, 어노테이션으로부터 스크립트 정보를 불러와 해당 메서드가 실행됩니다.

