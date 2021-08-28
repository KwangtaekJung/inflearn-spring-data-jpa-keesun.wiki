### 스프링 데이터 JPA: JPA Repository

- @EnableJpaRepositories
스프링 부트 사용할 때는 사용하지 않아도 자동 설정 됨.
스프링 부트 사용하지 않을 때는 @Configuration과 같이 사용.

- @Repository 애노테이션을 붙여야 하나 말아야 하나...
안붙여도 됩니다.
이미 붙어 있어요. 또 붙인다고 별일이 생기는건 아니지만 중복일 뿐입니다.

- 스프링 @Repository `<=스프링 프레임워크의 기본 기능`
SQLExcpetion 또는 JPA 관련 예외를 스프링의 DataAccessException으로 변환 해준다.
