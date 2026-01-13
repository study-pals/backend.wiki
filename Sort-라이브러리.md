# Cursor

이 문서는 `Cursor`, `@CursorDefault`, `SortTypeResolver`를 포함한 cursor 기반 페이징 사용/구현 방법과 `SortType` 확장 방법을 설명합니다.

## 1. 사용 방법

### 1) 컨트롤러에서 Cursor 받기
- 파라미터 타입: `com.studypals.global.request.Cursor`
- 어노테이션: `com.studypals.global.annotations.CursorDefault`
- 쿼리 파라미터: `cursor`, `size`, `sort`

```java
@GetMapping("/posts")
public CommonResponse<CursorResponse<PostDto>> listPosts(
        @CursorDefault(cursor = 0, size = 20, sort = "NEW") Cursor cursor) {
    // cursor.cursor(): 마지막으로 본 데이터의 기준 값
    // cursor.size(): 요청한 페이지 크기
    // cursor.sort(): 정렬 조건
    return postService.findPosts(cursor);
}
```

### 2) 각 파라미터/반환 의미
- `cursor`: 다음 페이지 조회의 기준이 되는 값 (기본값 `0`). `Cursor.isFirstPage()`는 `cursor == 0`일 때 `true`.
- `size`: 페이지 크기 (기본값 `10`).
- `sort`: 정렬 조건 문자열. `SortType` 구현 enum의 이름과 매칭되며, 대소문자 무시.
- 반환 객체 `Cursor`:
    - `long cursor`
    - `int size`
    - `SortType sort`

### 3) 요청 예시
```http
GET /posts?cursor=12345&size=20&sort=OLD
```

`cursor`, `size`, `sort`가 없으면 `@CursorDefault`의 값이 사용됩니다.

## 2. SortType 확장 방법 (예시 포함)

### 1) enum 추가
`SortType`을 구현하는 enum을 하나 추가합니다.

```java
@Getter
public enum NameSortType implements SortType {
    NAME_ASC("name", Sort.Direction.ASC),
    NAME_DESC("name", Sort.Direction.DESC);

    private final String field;
    private final Sort.Direction direction;

    NameSortType(String field, Sort.Direction direction) {
        this.field = field;
        this.direction = direction;
    }
}
```

- `field`는 **엔티티 필드명**이어야 합니다 (DB 컬럼명이 아니라 엔티티 필드명).
- `direction`은 `ASC`, `DESC` 중 하나.

### 2) SortTypeResolver에 등록
`ArgumentResolverConfig`에 추가해서 resolver가 인식하도록 등록합니다.

```java
@Bean
public SortTypeResolver sortTypeResolver() {
    return new SortTypeResolver(List.of(DateSortType.class, NameSortType.class));
}
```

### 3) 사용 예시
```http
GET /posts?sort=NAME_ASC
```

## 3. 구현 방법 요약

### 1) 요청 파라미터 -> Cursor 매핑
- `CursorDefaultResolver`가 `@CursorDefault Cursor` 파라미터를 처리합니다.
- `cursor`, `size`, `sort` 파라미터를 `NativeWebRequest`에서 꺼내고, 없으면 `@CursorDefault` 값 사용.
- `cursor`, `size`는 숫자 파싱 실패 시 `IllegalArgumentException` 발생.
- `sort`는 `SortTypeResolver`로 enum 이름 매칭 후 반환. 없거나 매칭 실패 시 `IllegalArgumentException`.

### 2) SortTypeResolver 매핑 방식
- 등록된 `SortType` 구현 enum 목록을 순회.
- 각 enum의 모든 상수(`getEnumConstants`)를 펼친 뒤, 이름(`name()`)을 대소문자 무시로 비교.
- 일치하는 첫 번째 값을 반환.

### 3) 정렬 적용 (Repository 쪽)
- `AbstractPagingRepository.getOrderSpecifier`에서 `SortType`의 `field`, `direction`을 사용해 Querydsl `OrderSpecifier` 생성.
- `field`에 대응하는 엔티티 필드 타입은 리플렉션으로 조회하고 캐싱.

혼동하기 쉬운 부분:
- `sort`는 **enum 이름**으로 매칭되며, `field` 값과는 다릅니다.
- `field`는 DB 컬럼명이 아닌 **엔티티 필드명**이어야 합니다.
- 새로운 `SortType`을 만들면 반드시 `SortTypeResolver`에 등록해야 매핑됩니다.

