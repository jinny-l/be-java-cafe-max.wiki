## ✔️ H2 DB에서 `user`로 테이블명을 생성하지 못하는 이슈

#### 상황:
`user`로 테이블명을 생성하는 쿼리를 날리면 `JdbcSQLSyntaxErrorException` 발생

#### 원인:
- H2 DB에 `user`는 예약어로 설정되어 있어서 해당 이름으로 테이블 생성 불가

#### 해결 방법:

1. `application.properties`에 예약어로 사용하지 않는 옵션 추가

```java
spring.datasource.url=jdbc:h2:~/cafe;DB_CLOSE_ON_EXIT=FALSE;NON_KEYWORDS=USER
```

2. 쿼리에 `user`를 쌍따움표(””)로 감싸기

#### 미해결 이슈

- 프로덕션 DB는 `embedded 모드`이며, 위 해결 방법으로 해결이 되었음
- 근데 테스트 코드 환경인 `메모리 모드`에서는 1번 방법이 적용되지 않음 → 이유를 모르겠음

<br/>

## ✔️ Join 쿼리 사용 시 `column is ambiguous` 에러가 발생하는 이슈

#### 원인 & 해결
- join할 테이블에 컬럼명 동일한 컬럼이 있으면 어떤 테이블의 컬럼인지 명시하지 않으면 에러 발생

<br/>

## ✔️ 프로그램 실행 시 `Application context not configured for this file` 에러가 발생하는 이슈

#### 원인 & 해결:
`WebMvcConfigurer` 구현체 클래스 위치가 `SpringBootApplication` 보다 상위에 위치해 발생