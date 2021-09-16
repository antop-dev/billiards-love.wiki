백엔드 프로젝트에는 `application.properties` 파일에서 민감한 정보를 암복호화 하는 [Jasypt](http://www.jasypt.org/)가 적용되어 있다.

```properties
spring.datasource.url=ENC(PwvJf8JxRdlHo2+6qL3ChE/LJZHZiQZUqUL9tRKeOZfZ4zJPeCeUJE1oghqX1OLD)
spring.datasource.username=ENC(js+6vO+F5I+lPWKVWIKqBg==)
spring.datasource.password=ENC(SpcDoRpPcnh741dihTASaFFvgozLBxwal6GL1+H3Ev8=)
```

그래서 프로그램을 실행할 때 `-Djasypt.encryptor.password=암호화키` 옵션을 항상 추가해줘야 한다.

1. IntelliJ로 실행

   ![IntelliJ](https://i.imgur.com/HEPUimW.png)

2. Gradle로 실행

   ```
   gradlew bootRun --args='--jasypt.encryptor.password=암호화키'
   ```

3. Java로 실행

   ```
   java -jar back-end-1.0.0.jar --jasypt.encryptor.password=암호화키
   ```