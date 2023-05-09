## ✔️ Template 경로 매핑이 안되는 이슈
#### 문제:
- `cannot resolve mvc view 'index'` 이슈 발생

![image](https://github.com/jinny-l/be-java-cafe-max/assets/108214590/e0ac3942-c184-4760-8ec5-8f542ec4e19f)
    
#### 원인:
- `Template Engine` 미설정으로 인해 발생
- 스프링부트의 ViewResolver 디폴트 경로는 `src/main/resources/templates/`를 탐색하기 때문에
- `templates` 하위가 아닌 다른 곳에 정적 리소스를 저장할 시 `application.properties` 혹은 `yml`에 탐색할 폴더 위치를 명시해줘야한다.
- 설정 예시
```
spring.thymeleaf.prefix=classpath:/폴더 이름/
```
    
#### 해결:
- html 파일을 static 폴더에서 templates 하위로 이동

<br/>
