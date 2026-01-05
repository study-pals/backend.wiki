## 0. 서론
> author : unikal1 (이상혁) <br>
> created date : 2026-01-03 <br>
> issue : #142

### 문제상황
기존 try-catch 로 `DataIntegrityViolationException` 을 잡아, 재시도 전략을 구성하였으나 저장 실패 시 해당 트랜잭션은 `rollback-only` 
마킹이 되어 있어 DB 에 재시도 결과가 적용되지 않습니다. 


- 해결 방안 1 : MySQL 을 사용하니 native query 를 사용하여 `ON DUPLICATE` 를 사용하는 방안
  - 단점 : DB 종속성이 생김
  - 장점 : 코드가 깔끔해짐
- 해결 방안 2 : transaction 을 `REQUIRED_NEW` 를 이용해 분리
  - 단점 : 외부 트랜잭션 원자성 분리 - 로직 구성이 지저분해짐
- 해결 방안 3 : AOP 를 사용해 재시도용 선언적 어노테이션 정의
  - 장점 : 코드가 깔끔해지고, 재사용 및 세부적인 설정이 가능해짐

위 사안을 필두로 하여 해결방안 3을 적용하고자 하였습니다. 1, 2안의 경우 단점이 너무 치명적이라 판단하였습니다.

## 1. 사용 방법
`@RetryTx` 어노테이션은 `@Transactional` 어노테이션을 대체할 수 있습니다. 이는 트랜잭션 내에서 실패 시, 재시도를 가능하게 하는 어노테이션입니다.
선언 가능한 인자는 다음과 같습니다.

### RetryTx 파라미터
| 파라미터 | 타입 | 기본값                                                                   | 설명 |
|---------|------|-----------------------------------------------------------------------|------|
| maxAttempts | int | 3                                                                     | 최대 시도 횟수 (최초 실행 + 재시도 포함) |
| backoffMs | long | 200                                                                   | 재시도 전 대기 시간(ms) |
| multiplier | double | 1.0                                                                   | backoff 증가 배율 (1.0=고정, 2.0=지수 증가) |
| maxBackoffMs | long | 2000                                                                  | backoff 최대 상한(ms) |
| retryFor | Class[] | PessimisticLockingFailureException, <br> TransientDataAccessException | 이 예외가 발생하면 재시도 |
| noRetryFor | Class[] | {}                                                                    | 이 예외는 재시도하지 않음 |

### Transactional 파라미터
| 파라미터 | 타입 | 기본값 | 설명 |
|---------|------|--------|------|
| propagation | Propagation | REQUIRED | 트랜잭션 전파 방식 |
| isolation | Isolation | DEFAULT | 트랜잭션 격리 수준 |
| timeout | int | -1 | 트랜잭션 타임아웃(초), -1은 무제한 |
| readOnly | boolean | false | 읽기 전용 트랜잭션 여부 |
| rollbackFor | Class[] | {} | 이 예외도 롤백 처리 |
| noRollbackFor | Class[] | {} | 이 예외는 롤백하지 않음 |


`RetryTx` 어노테이션은 transaction 자체를 재시도합니다. 즉, 트랜잭션이 실패하면, 해당 트랜잭션을 종료하고 새로운 트랜잭션을 열어 재시도하는 
로직을 포함하고 있습니다. 

해당 어노테이션은 기본적으로 `trasient` 예외(DeadLock 등의 문제로 발생하는 예외 - 재시도 시 해결 가능) 를 잡으나,
설정을 통해 `nonTrasient` 역시도 재시도할 수 있습니다. 단 후자의 경우, 내부적으로 존재 여부 확인 등의 과정이 필수적으로 필요합니다.

```java
@Retry(
    maxAttempts = 3,
    backoffMs = 200,
    multiplier = 1.5,
    retryFor = {
        PessimisticLockingFailureException.class,
        TransientDataAccessException.class
    }
)
public void upsert(SomeDto dto) {
}

```
## 2. 구현
`@RetryTx` 어노테이션은 `@Transactional` 을 같이 정의하였습니다. `@AliasFor` 를 통해 transactional 에서 사용하는 값에 대해, 같이 정의가
가능하도록 하였습니다. 실제 재시도 로직은 `RetryTxAspect` 객체에 정의되어 있습니다.

```java
@Slf4j
@Aspect
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class RetryTxAspect {

    @Around("@annotation(retryTx)")
    public Object around(ProceedingJoinPoint pjp, RetryTx retryTx) throws Throwable {

        int maxAttempts = Math.max(1, retryTx.maxAttempts());
        long backoff = Math.max(0, retryTx.backoffMs());
        double multiplier = Math.max(1.0, retryTx.multiplier());
        long maxBackoff = Math.max(backoff, retryTx.maxBackoffMs());

        Throwable last = null;

        for (int attempt = 1; attempt <= maxAttempts; attempt++) {
            try {
                return pjp.proceed(); // 다음 advice(@Transactional) 실행
            } catch (Throwable raw) { // raw throwable 받음
                Throwable ex = unwrap(raw);
                last = ex;

                if (!isRetryable(ex, retryTx)) { // 어노테이션에서 정의한 exception 필터링
                    throw ex;
                }

                if (attempt == maxAttempts) { // 재시도 최대 횟수 초과 시 종료
                    throw ex;
                }

                long sleepMs = calcBackoff(backoff, multiplier, maxBackoff, attempt); // 재시도 시 일정 기간 waiting

                log.warn(
                        "[RetryTx] attempt {}/{} failed: {}: {} (sleep {}ms) - {}",
                        attempt,
                        maxAttempts,
                        ex.getClass().getSimpleName(),
                        ex.getMessage(),
                        sleepMs,
                        pjp.getSignature().toShortString());

                sleep(sleepMs);
            }
        }

        // 실제 여기까지 도달하지 않음
        throw last;
    }
}
```

`@Aspect` 는 해당 객체를 Aspect 로 등록하고, spring 내부적으로 `Advisor` 를 생성합니다. 
기본적으로 advisor 가 등록된 메서드 호출 시 다음과 같은 과정을 통해 메서드가 호출됩니다.
```scss
Client
  ↓
Proxy (AOP)
  ↓
[Advisor Chain]
  ├─ @Around (before 부분)
  ├─ @Before
  ↓
Target Method
  ↑
  ├─ @AfterReturning / @AfterThrowing
  ├─ @After
  ↑
  └─ @Around (after 부분)
  ↑
Client
```

현재는 이 중 `Target Method(원본 메서드)` 이전의 `@Around` 만 정의 및 사용하고 있습니다. 

`@Order` 는 해당 `advisor chain` 에서의 순서를 지정하며, `HIGHEST_PRECEDENCE` 옵션을 통해 최상위로 끌어올렸습니다. 그 까닭은, `Transactional` 보다
높은 순위를 가짐으로서, 재시도 시 새로운 트랜잭션을 열기 위함입니다.

`@Around` 는 value 에 대해, 해당 메서드의 advisor 메서드 임을 정의합니다. 위의 경우 `retryTx` 어노테이션이 있는 경우를 명시하였습니다.

예외는 unwrap 메서드에 의해 변환되며 이는 다음과 같습니다.
```java
    private Throwable unwrap(Throwable t) {
        if (t instanceof UndeclaredThrowableException ute && ute.getUndeclaredThrowable() != null) {
            return ute.getUndeclaredThrowable();
        }
        return t;
    }
```
spring aop 는 선언되지 않은 check 예외가 밖으로 나가려고 하면, jvm 규칙상 그대로 던질 수 없어 `UndeclaredThrowableException`으로 감싸 던집니다.
따라서, 실제 예외를 얻기 위해선 이를 unwrap 하는 과정이 필요합니다.

> 가령, 인터페이스에 `void work()` 로 정의된 메서드가 있고, 이에 대한 프록시 내부 구현은 `void work() throws IOException` 
> 으로 되어 있다고 가정해보겠습니다. 이때, IOException 은 인터페이스에서 정의되어 있지 않아 사실 상 컴파일이 불가능하나 프록시로 정의된 구현
> 객체는 이를 컴파일 단계에서 구분하지 못합니다. 따라서 IOException 을 `Undeclared~` 로 감싸 던지도록 합니다. 

기본적으로 재시도는 최초 1회 이후 시간이 backoff * multiplier 만큼 지속적으로 maxBackoff 까지 딜레이를 가지고 시도합니다. 