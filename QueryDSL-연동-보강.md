#### Customize the Base Repository
- https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#repositories.customize-base-repository
- 설명이 변경됨. 하지만 기존 강의 내용에서 이미 설명된 것 같음.

#### Querydsl 연동하는 방법 정리
- 방법1. QuerydslPredicateExecutor을 추가로 상속 형태
- 방법2. QuerydslRepositorySupport를 추가로 상속 형태
  - QuerydslRepositorySupport 자체로는 제약 사항이 있어서 커스터마이징해서 사용한다.
- 방법3. 사용자 정이 인터페이스에 JPAQuery를 주입 받아 쿼리를 작성하는 형태
  - JPAQuerys는 JPAQueryFacory를 통해 얻는다.