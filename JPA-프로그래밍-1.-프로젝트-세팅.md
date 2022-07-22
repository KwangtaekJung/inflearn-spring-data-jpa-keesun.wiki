#### 의존성 추가
- PostgreSQL Driver 추가
```xml
<dependency>
   <groupId>org.postgresql</groupId>
   <artifactId>postgresql</artifactId>
</dependency>
```

#### PostgreSQL 설치 및 서버 실행 (docker)
```
teddy@DESKTOP-72EP283:/mnt/c/WorkSpace/study/inflearn/inflearn-spring-data-jpa-keesun$ docker run -p 5432:5432 -e POSTGRES_PASSWORD=pass -e POSTGRES_USER=keesun -e POSTGRES_DB=springdata --name postgres_boot -d postgres
16071afa93e33162617a04977345776a664e1d6fbf64078472da61f19e587cc4

teddy@DESKTOP-72EP283:/mnt/c/WorkSpace/study/inflearn/inflearn-spring-data-jpa-keesun$ docker ps
CONTAINER ID   IMAGE      COMMAND                  CREATED         STATUS         PORTS                                       NAMES
16071afa93e3   postgres   "docker-entrypoint.s…"   6 seconds ago   Up 5 seconds   0.0.0.0:5432->5432/tcp, :::5432->5432/tcp   postgres_boot

teddy@DESKTOP-72EP283:/mnt/c/WorkSpace/study/inflearn/inflearn-spring-data-jpa-keesun$ docker exec -i -t postgres_boot bash

root@16071afa93e3:/# su - postgres

postgres@16071afa93e3:~$ psql springdata
psql: error: FATAL:  role "postgres" does not exist

postgres@16071afa93e3:~$ psql --username keesun --dbname springdata
psql (13.4 (Debian 13.4-1.pgdg100+1))
Type "help" for help.

springdata=# \list
                              List of databases
    Name    | Owner  | Encoding |  Collate   |   Ctype    | Access privileges
------------+--------+----------+------------+------------+-------------------
 postgres   | keesun | UTF8     | en_US.utf8 | en_US.utf8 |
 springdata | keesun | UTF8     | en_US.utf8 | en_US.utf8 |
 template0  | keesun | UTF8     | en_US.utf8 | en_US.utf8 | =c/keesun        +
            |        |          |            |            | keesun=CTc/keesun
 template1  | keesun | UTF8     | en_US.utf8 | en_US.utf8 | =c/keesun        +
            |        |          |            |            | keesun=CTc/keesun
(4 rows)

springdata=# \dt
Did not find any relations.

springdata=# create table account (id int, username varchar(255), password varchar(255));
CREATE TABLE
springdata=# \dt
         List of relations
 Schema |  Name   | Type  | Owner
--------+---------+-------+--------
 public | account | table | keesun
(1 row)

springdata=#

springdata=# select * from account;
 id | username | password
----+----------+----------
(0 rows)

```

#### 데이터베이스 실행
- PostgreSQL 도커 컨테이너 재사용
- docker start postgres_boot

#### 스프링 부트
- 스프링 부트 v2.*
- 스프링 프레임워크 v5.*
<img src='https://user-images.githubusercontent.com/78452555/180367844-96d9357a-2b20-439b-a131-58020e0a4aca.png' width=700>

#### 스프링 부트 스타터 JPA
- JPA 프로그래밍에 필요한 의존성 추가
  - JPA v2.*
  - Hibernate v5.*
- 자동 설정: HibernateJpaAutoConfiguration `<=JPA를 사용할 때 필요한 모든 Bean을 등록해줌.`
  - 컨테이너가 관리하는 EntityManager (프록시) 빈 설정 `<=LocalContainerEntityManagerFactoryBean`
  - PlatformTransactionManager 빈 설정

#### JDBC 설정
- jdbc:postgresql://localhost:5432/springdata
- keesun
- pass

#### application.properties 
- spring.jpa.properties.hibernate.jdbc.lob.non_contextual_creation=true `<=최신 버전에서는 설정하지 않아도 warning 발생하지 않음.`
- spring.jpa.hibernate.ddl-auto=create

#### JPA, Hibernate의 API 사용 가능
- 가능은 하지만 실무에서는 거의 사용하지 않을 것이다. Spring Data JPA를 사용한다.
```java
@Component
@Transactional
public class AppRunner implements ApplicationRunner {

    @PersistenceContext
    EntityManager entityManager;

    @Override
    public void run(ApplicationArguments args) throws Exception {
        Account account = new Account();
        account.setUsername("keesun");
        account.setPassword("jpa");

        entityManager.persist(account);

        // Hibernate API(ex Session)도 직접 사용 가능함.
        Account account1 = new Account();
        account1.setUsername("jung");
        account1.setPassword("spring");
        Session session = entityManager.unwrap(Session.class);
        session.save(account1);
    }
}
```