### JPA 프로그래밍: 1대다 맵핑
 
- 관계에는 항상 두 엔티티가 존재 합니다.
  - 둘 중 하나는 그 관계의 주인(owning)이고
  - 다른 쪽은 종속된(non-owning) 쪽입니다.
  - 해당 관계의 반대쪽 레퍼런스를 가지고 있는 쪽이 주인.

- 단방향에서의 관계의 주인은 명확합니다.
  - 관계를 정의한 쪽이 그 관계의 주인입니다.

- 단방향 @ManyToOne
  - 기본값은 FK 생성
```java
@Entity
@Getter @Setter
public class Account {

    @Id @GeneratedValue
    private Long id;

    @Column(nullable = false, unique = true)
    private String username;

    private String password;
}
```
```java
@Entity
@Getter @Setter
public class Study {

    @Id @GeneratedValue
    private Long id;

    private String name;

    @ManyToOne
    private Account account;
}
```
```java
@Component
@Transactional
public class AppRunner implements ApplicationRunner {

    @PersistenceContext
    EntityManager entityManager;

    @Override
    public void run(ApplicationArguments args) throws Exception {
        Account account = new Account();
        account.setUsername("jung");
        account.setPassword("spring");

        Study study = new Study();
        study.setName("Spring Data JPA");
        study.setAccount(account);

        Session session = entityManager.unwrap(Session.class);
        session.save(account);
        session.save(study);
    }
}
```
```
springdata=# select * from account;
 id | password | username
----+----------+----------
  1 | spring   | jung
(1 row)

springdata=# select * from study;
 id |      name       | account_id
----+-----------------+------------
  2 | Spring Data JPA |          1
(1 row)

```


- 단방향 @OneToMany
  - 기본값은 조인 테이블 생성
```java
@Entity
@Getter @Setter
public class Account {

    @Id @GeneratedValue
    private Long id;

    @Column(nullable = false, unique = true)
    private String username;

    private String password;

    @OneToMany
    private Set<Study> studies = new HashSet<>();
}
```
```java
@Entity
@Getter @Setter
public class Study {

    @Id @GeneratedValue
    private Long id;

    private String name;
}
```
```java
@Component
@Transactional
public class AppRunner implements ApplicationRunner {

    @PersistenceContext
    EntityManager entityManager;

    @Override
    public void run(ApplicationArguments args) throws Exception {
        Account account = new Account();
        account.setUsername("jung");
        account.setPassword("spring");

        Study study = new Study();
        study.setName("Spring Data JPA");

        account.getStudies().add(study);

        Session session = entityManager.unwrap(Session.class);
        session.save(account);
        session.save(study);
    }
}
```
```
springdata=# select * from account;
 id | password | username
----+----------+----------
  1 | spring   | jung
(1 row)

springdata=# select * from study;
 id |      name
----+-----------------
  2 | Spring Data JPA
(1 row)

springdata=# select * from account_studies;
 account_id | studies_id
------------+------------
          1 |          2
(1 row)
```
> 여기서 생성된 account_studies 테이블은 수작업으로 `drop table account_studies;` 해줘야 한다.  
  `spring.jpa.hibernate.ddl-auto=create`로 설정하면 기존에 있던 테이블만 지우고 새로 만든다.

- 양방향
  - FK 가지고 있는 쪽이 오너 따라서 기본값은 @ManyToOne 가지고 있는 쪽이 주인.
  - 주인이 아닌쪽(@OneToMany쪽)에서 mappedBy 사용해서 관계를 맺고 있는 필드를 설정해야 합니다.
    - mappedBy를 설정하지 않으면 서로 연관 관계가 없는 단방향 2개가 설정된 것이다.

- 양방향
  - @ManyToOne (이쪽이 주인)
  - @OneToMany(mappedBy)
  - 주인한테 관계를 설정해야 DB에 반영이 됩니다.
    - 주인이 아닌 쪽에 설정하면 DB에 반영되지 않는다.
```java
@Entity
@Getter @Setter
public class Account {

    @Id @GeneratedValue
    private Long id;

    @Column(nullable = false, unique = true)
    private String username;

    private String password;

    @OneToMany(mappedBy = "owner")
    private Set<Study> studies = new HashSet<>();
}
```
```java
@Entity
@Getter @Setter
public class Study {

    @Id @GeneratedValue
    private Long id;

    private String name;

    @ManyToOne
    private Account owner;
}
```
```
@Component
@Transactional
public class AppRunner implements ApplicationRunner {

    @PersistenceContext
    EntityManager entityManager;

    @Override
    public void run(ApplicationArguments args) throws Exception {
        Account account = new Account();
        account.setUsername("jung");
        account.setPassword("spring");

        Study study = new Study();
        study.setName("Spring Data JPA");

        account.getStudies().add(study); // 없어도 되지만 객체 관계를 생각했을 때 같이 설정함.
        study.setOwner(account);  // 주인쪽에 설정해줘야 함.

        Session session = entityManager.unwrap(Session.class);
        session.save(account);
        session.save(study);
    }
}
```
```
springdata=# select * from account;
 id | password | username
----+----------+----------
  1 | spring   | jung
(1 row)

springdata=# select * from study;
 id |      name       | owner_id
----+-----------------+----------
  2 | Spring Data JPA |        1
(1 row)

```
> 아래와 같이 연관 관계에 대한 설정(convenient method)을 Entity안에 넣는 것이 일번적임.
```java
@Entity
@Getter @Setter
public class Account {

    @Id @GeneratedValue
    private Long id;

    @Column(nullable = false, unique = true)
    private String username;

    private String password;

    @OneToMany(mappedBy = "owner")
    private Set<Study> studies = new HashSet<>();

    //convenient method
    public void addStudy(Study study) {
        this.getStudies().add(study);
        study.setOwner(this);
    }

    public void removeStudy(Study study) {
        this.getStudies().remove(study);
        study.setOwner(null);
    }
}
```
``java
@Component
@Transactional
public class AppRunner implements ApplicationRunner {

    @PersistenceContext
    EntityManager entityManager;

    @Override
    public void run(ApplicationArguments args) throws Exception {
        Account account = new Account();
        account.setUsername("jung");
        account.setPassword("spring");

        Study study = new Study();
        study.setName("Spring Data JPA");

//        account.getStudies().add(study); // 없어도 되지만 객체 관계를 생각했을 때 같이 설정함.
//        study.setOwner(account);  // 주인쪽에 설정해줘야 함.
        account.addStudy(study);

        Session session = entityManager.unwrap(Session.class);
        session.save(account);
        session.save(study);
    }
}
```