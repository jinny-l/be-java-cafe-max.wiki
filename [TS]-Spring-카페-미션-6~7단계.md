## ✔️ MySQL DDL 실행 오류

### 상황:
프로그램 실행 시 자동으로 DDL이 실행되는데 `there can be only one auto column and it must be defined as a key` 오류 발생

### 원인:
- 자동 증가하는 Id 값이 있었는데 `users` 테이블에서 PK는 loginId로 되어 있었다.
- MySQL에서 auto increment 값은 PK로 지정되어야 한다.

<br/>

## ✔️ MySQL 드라이버 인식 오류

### 상황:
- `build.gradle`에 `MySQL` 의존성을 주입 후, 드라이버가 인식이 되지 않는 오류 발생

### 원인 & 해결방법:
- 의존성 주입 시, 버전 명시 필요
```
runtimeOnly 'mysql:mysql-connector-java:8.0.28'
```
- 상세 내용은 [블로그](https://velog.io/@jinny-l/Spring-MySQL-%EC%97%B0%EB%8F%99-Production-Test-%ED%99%98%EA%B2%BD#2-buildgradle%EC%97%90-%EC%9D%98%EC%A1%B4%EC%84%B1-%EC%84%A4%EC%A0%95)에 별도로 정리해둠

<br/>

## ✔️ 테스트 환경 DataSource 인식 오류

### 상황:
- 기존에 `In-Memory` 방식으로 H2 DB를 사용했는데, MySQL로 테스트 환경 변경 후 `Failed to replace DataSource with an embedded database for tests` 오류 발생

### 원인:
- 테스트 환경 디폴트 설정은 임베디드 방식으로, MySQL의 물리 DB를 사용해서 오류 발생
- - 상세 내용은 [블로그](https://velog.io/@jinny-l/Spring-MySQL-%EC%97%B0%EB%8F%99-Production-Test-%ED%99%98%EA%B2%BD#%EC%B0%B8%EA%B3%A0-%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%99%98%EA%B2%BD%EC%97%90-mysql-%EC%97%B0%EB%8F%99%ED%95%98%EA%B8%B0)에 별도로 정리해둠

### 해결:
- 하기와 같이 어노테이션을 추가하여 디폴트 설정 변경

```java
@JdbcTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class Test {
}
```
