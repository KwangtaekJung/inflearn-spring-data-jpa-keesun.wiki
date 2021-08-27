### 스프링 데이터 Common: 기본 리포지토리 커스터마이징

- 모든 리포지토리에 공통적으로 추가하고 싶은 기능이 있거나 덮어쓰고 싶은 기본 기능이 있다면 

  - JpaRepository를 상속 받는 인터페이스 정의
    - @NoRepositoryBean
  - 기본 구현체를 상속 받는 커스텀 구현체 만들기
  - @EnableJpaRepositories에 설정
    - repositoryBaseClass


```java
@NoRepositoryBean
public interface MyRepository<T, ID extends Serializable> extends JpaRepository<T, ID> {

    boolean contains(T entity);
}
```
```java
public class SimpleMyRepository<T, ID extends Serializable> extends SimpleJpaRepository<T, ID> implements MyRepository<T, ID> {

    private EntityManager entityManager;

    public SimpleMyRepository(JpaEntityInformation<T, ?> entityInformation, EntityManager entityManager) {
        super(entityInformation, entityManager);
        this.entityManager = entityManager;
    }

    @Override
    public boolean contains(T entity) {
        return entityManager.contains(entity);
    }
}
```
```java
@SpringBootApplication
@EnableJpaRepositories(repositoryBaseClass = SimpleMyRepository.class)
public class InflearnSpringDataJpaKeesunApplication {
  ...
}
```

```java
  public interface PostRepository extends MyRepository<Post, Long> {
  ...
}
```
