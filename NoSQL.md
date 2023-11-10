# NoSQL

## 일반적 특징

- 데이터 간의 관계를 정의하지 않음
- 중복 허용
    - rdbms는 정규화를 통해 중복을 피함
    - application 레벨에서 중복된 데이터들이 모두 최신 데이터를 유지할 수 있도록 관리해야 함
    - **데이터가 자주 변경된다면 중복된 데이터들을 모두 변경**해야 함
- PB급 대용량 데이터 저장
- 데이터를 여러 대의 서버에 분산해 저장하고, 분산 시 데이터를 상호 복제해 데이터 유실 x
- 유연한 스키마
    - 사전에 스키마를 정의하지 않아도 저장될 수 있음
    - application 레벨에서 스키마 관리가 필요
- ACID 일부를 포기하고 high-throughput, low-latency 추구

### Key-Value

- Redis, Memcached
- NoSQL 데이터베이스 중 가장 단순한 형태
- key를 기준으로 데이터를 조회하고, value로 데이터를 저장
- unique한 key에 하나의 value를 가짐
- 사용자 세션 정보를 캐시하고 저장하는 데 흔히 사용
- 한 번에 여러 레코드를 가져와야 할 경우 적합하지 않음

### Document

- MongoDB, CouchDB
- 준정형 데이터를 관리하는 데에 유용
- JSON, XML 또는 BSON 형식으로 저장
- 유연한 스키마
- 제품에 따라 추가 기능(Sorting, Join, grouping) 지원
- 컨텐츠 관리 시스템 및 사용자 프로필 등에 사용

### Graph 타입

- neo4j, FlockDB
- node를 사용해 데이터를 저장하고, edge를 사용해 데이터 관계 저장
- 소셜 네트워크, 예약 시스템, 사기 감지 등에 적용

### SQL vs NoSQL

- NoSQL에서는 하나의 컬렉션(SQL DB의 테이블과 같음)에는 서로다른 구조의 데이터가 들어갈 수 있다. 
즉, 스키마가 정해져있지 않다.
- 조인이 없고, Aggregation과 SubDocument(컬렉션안의 컬렉션)라는 걸 사용하는 것 같다. 잘 모르겠음…

## 참조

https://www.ibm.com/kr-ko/topics/nosql-databases

[[데이터베이스? SQL? NoSQL? 4분만에 정리해드립니다. (ft. AWS Innovate)](https://www.youtube.com/watch?v=IAMdPn3YCG4)](https://www.youtube.com/watch?v=IAMdPn3YCG4)

https://www.youtube.com/watch?v=sqVByJ5tbNA

https://www.youtube.com/watch?v=Dvi_TsBMFJo&t=672s