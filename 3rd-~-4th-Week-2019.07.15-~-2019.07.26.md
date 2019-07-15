#### 과제

> 1. 2주차의 Swagger의 API 사양이 어떤 시나리오를 거쳐 완료되었는지에 대한 결과물을 작성한다.
>
>    ㄴ java task(어떤 테스트케이스를 사용해서 어떤 결과가 나왔는지에 대한 결과)
>
> 2. BackEnd API의 완전 구현

#### 목표

> 1. 결과물의 100% 완성이 1차 목표이되 완성에 **집착하지 않는다.** 
> 2. JSP 리턴이 아닌, Back-End **API**의 의미와 역할 그대로를 학습한다.
> 3. 최대한 **과정을 학습하고**, 주어진 업무의 계획을 세우며, 어떻게 효율적으로 단계를 밟아나갈 수 있는지에 대한 예행연습을 진행한다.

#### 
#### 제출 양식

예시)

작업 계획

| API 목록     | URL    | 예상일정   | 예상소요시간 | 개발일정   | 개발시간 | 작업결과서                |
| ------------ | ------ | ---------- | ------------ | ---------- | -------- | ------------------------- |
| 로그인 API   | /login | 2019.07.15 | 3H           | 2019.07.16 | 4H       | [link](#) (미진행시 공백) |
| 회원가입 API | /join  | 2019.07.15 | 3H           | 2019.07.16 | 4H       | [link](#)                 |
| ...          |        |            |              |            |          |                           |



<API 작업 결과 양식 - API별> (작업결과서 link의 내용)

- Request

  Post

  Params:

  ​	user_id = 사용자 ID

  ​	user_pwd = 사용자 비밀번호

  ​	client_ip = 사용자 접근 IP

- Response

  Response Code : 200 : 성공

  ​	……..<성공 케이스>

  Response Code : 400 : 실패

  ​	case1. 사용자ID 형식 오류

  ​		<내용>

  ​	case2. 사용자 ID값 없음

  ​		<내용>

- 동작 Code

  a.java - github link

  ```java
  // critical codes...
  ```

  b.java - github link

  ```java
  // critical codes...
  ```

- TC Code

  aTest.java - github link

  ```java
  // critical codes...
  ```

- Appendix.
  - 생각한 일정대로 나오지 않았다면, 이유 Comment



------

### ETC Todo
- 제출양식(작업계획 & API 작업 결과 양식) Pretty Form 찾기

- 테스트 DB Column 구성

- jUnit init() 구성 : 테스트시 DB컬럼 초기화 작업 - (항상 깨끗한 테스트 환경)

- Spring Data Redis 테스트

  - ~~Redis 설치~~
  - Lettuce vs ~~Jedis~~
    - Lettuce Connector Configuration
  - CartVo (RedisHash)
  - 장바구니 : Redis 연동 테스트
  - Logging 처리 : Logging 항목 정리 및 적용

  