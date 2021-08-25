### 스프링 데이터 Common: Repository

![image](https://user-images.githubusercontent.com/78452555/130794833-45fdc4f2-e5c0-433d-9057-26a0f5a3b321.png)

- @NoRepositoryBean

- Test 할때는 H2 Database를 사용하여 Postgres에는 영향이 없도록 한다.
  - H2 의존성만 추가하면 Test 수행 시에는 기본적으로 메모리 DB를 사용하도록 되어 있다.
```xml
		<dependency>
			<groupId>com.h2database</groupId>
			<artifactId>h2</artifactId>
			<scope>test</scope>
		</dependency>
```