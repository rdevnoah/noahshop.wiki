#### 과제
[link](https://github.com/rdevnoah/noahshop/wiki/회원가입API)
> 1. 2주차의 Swagger의 API 사양이 어떤 시나리오를 거쳐 완료되었는지에 대한 결과물을 작성한다.
>
>  ㄴ java task(어떤 테스트케이스를 사용해서 어떤 결과가 나왔는지에 대한 결과)
>
> 2. BackEnd API의 완전 구현

#### 목표

> 1. 결과물의 100% 완성이 1차 목표이되 완성에 **필수기능 구현** 후 추가구현한다.
> 2. JSP 리턴이 아닌, Back-End **API**의 의미와 역할 그대로를 학습한다.
> 3. 최대한 **과정을 학습하고**, 주어진 업무의 계획을 세우며, 어떻게 효율적으로 단계를 밟아나갈 수 있는지에 대한 예행연습을 진행한다.

#### Enhanced Thinking

> 1. MSA 를 생각한 API 구현
>
> ㄴ BackEnd API를 호출하며 HTTP 통신할 수 있는 Spring mvc(사실 http통신 구현체가 있는 프레임웍 혹은 언어 어떤 것이든. 이하 Front) 의 요청에 따라 정확한 API의 역할
>
> 2. 트랜젝션?
>
> ㄴ 각각 API화 해놓은 로직들을 어떻게 트랜젝션 처리할 것인가? 
>
> ㄴ Front에서 http로 온 요청을 각각 처리하는 api들이 트랜젝션 처리해야하는 상황이 생긴다. 
>
> ​		ㄴ API들을 또다시 묶어서 비즈니스로직을 구성한다? -> MSA의 의미가 있나? -> 모노리틱한 마이크로서비스(?)
>
> ㄴ TCC? - 참고글 [[link]]([https://www.popit.kr/rest-%EA%B8%B0%EB%B0%98%EC%9D%98-%EA%B0%84%EB%8B%A8%ED%95%9C-%EB%B6%84%EC%82%B0-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EA%B5%AC%ED%98%84-1%ED%8E%B8/](https://www.popit.kr/rest-기반의-간단한-분산-트랜잭션-구현-1편/))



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

### 바로가기 Link

1. Test Database 환경 및 Test Data Query [link]
2. MSA를 기반한 API 서버 구현 시 기존 목표와 현재 구성 [link]
3. 개인정보 암호화 방식 선택 [link]
4. DB테이블 수정사항 [link] 
5. Redis를 이용한 장바구니 구현 과정 [link]
6. 부족한 사항 [link]

### Progress

#### 작업계획

| API 목록                      | URL                                          | 예상일정   | 예상소요시간 | 개발일정   | 개발시간 | 작업결과서                                                   |
| ----------------------------- | -------------------------------------------- | ---------- | ------------ | ---------- | -------- | ------------------------------------------------------------ |
| 회원가입 API                  | PUT<br />/api/user/join                      | 2019.07.16 | 3H           | 2019.07.16 | 4H 30M   | [[link]([https://github.com/rdevnoah/noahshop/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85API](https://github.com/rdevnoah/noahshop/wiki/회원가입API))] |
| ID 중복확인API                | GET<br />/api/user/checkId/{id}              | 2019.07.16 | 1H           | 2019.07.16 | 1H       | [[link]([https://github.com/rdevnoah/noahshop/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85API](https://github.com/rdevnoah/noahshop/wiki/ID중복확인API))] |
| 관리자옵션등록API             | PUT<br />/api/admin/option                   | 2019.07.17 | 1H           | 2019.07.17 | 1H       | [[link]([https://github.com/rdevnoah/noahshop/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85API](https://github.com/rdevnoah/noahshop/wiki/회원가입API))] |
| 관리자카테고리등록API         | PUT<br />/api/admin/category                 | 2019.07.18 | 1H           | 2019.07.18 | 40M      | [[link]([https://github.com/rdevnoah/noahshop/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85API](https://github.com/rdevnoah/noahshop/wiki/관리자카테고리등록API))] |
| **DB테이블 수정**             |                                              |            |              | 2019.07.18 | 2H       |                                                              |
| 관리자상품등록API             | PUT<br />/api/admin/product                  | 2019.07.18 | 1H           | 2019.07.23 | 2H       | [[link]([https://github.com/rdevnoah/noahshop/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85API](https://github.com/rdevnoah/noahshop/wiki/관리자상품등록API))] |
| **DB테이블 수정**             |                                              |            |              | 2019.07.25 | 2H       |                                                              |
| 상품상세보기API               | GET:/api/product/detail/{no}                 | 2019.07.25 | 1H           | 2019.07.25 | 2H       | [[link]([https://github.com/rdevnoah/noahshop/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85API](https://github.com/rdevnoah/noahshop/wiki/상품상세보기API))] |
| 주문등록API                   | PUT:/api/order                               | 2019.07.26 | 2H           | 2019.07.29 | 1H       | [[link]([https://github.com/rdevnoah/noahshop/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85API](https://github.com/rdevnoah/noahshop/wiki/주문등록API))] |
| 메인상품목록API               | GET<br />/                                   | 2019.07.18 | 1H           | 2019.07.30 | 1H       | [[link]([https://github.com/rdevnoah/noahshop/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85API](https://github.com/rdevnoah/noahshop/wiki/메인상품목록API))] |
| 카테고리별상품목록API         | GET<br />/api/product/{categoryNo}           | 2019.07.19 | 2H           | 2019.07.19 | 30M      | [[link]([https://github.com/rdevnoah/noahshop/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85API](https://github.com/rdevnoah/noahshop/wiki/관리자카테고리등록API))] |
| 회원주문내역API               | GET<br />/api/user/orderlist/{no}            | 2019.07.22 | 3H           | 2019.07.29 | 30M      | link                                                         |
| 개인정보수정가져오기API       | GET<br />/api/user/modifyform/{no}           | 2019.07.30 | 30           | 2019.07.30 | 20M      | link                                                         |
| 개인정보수정API               | PUT<br />/api/user/modify                    | 2019.07.22 | 2H           | 2019.07.30 | 30M      | link                                                         |
| 관리자회원리스트API           | GET<br />/api/admin/user/list                | 2019.07.23 | 2H           | 2019.07.30 | 30M      | link                                                         |
| 관리자회원검색API             | GET<br />/api/admin/user/search/{id}         | 2019.07.30 | 30M          | 2019.07.30 | 20M      | link                                                         |
| 관리자주문리스트API           | GET<br />/api/admin/order/list               | 2019.07.23 | 2H           | 2019.07.29 | 30M      | link                                                         |
| 관리자상품리스트API           | GET<br />/api/admin/product/list             | 2019.07.30 | 30M          | 2019.07.30 | 30M      | link                                                         |
| 관리자상품상세정보API         | GET<br />/api/admin/product/detail/{no}      | 2019.07.30 | 30M          | 2019.07.30 | 30M      | link                                                         |
| 관리자상품수정폼가져오기API   | GET<br />/api/admin/product/modifyform/{no}  | 2019.07.31 | 1H           | 2019.07.31 | 1H       | link                                                         |
| 관리자상품재고수정API         | POST<br />/api/amin/product                  | 2019.07.31 | 1H           | 2019.07.31 | 1H       | link                                                         |
| 관리자주문상세정보가져오기API | GET<br />/api/admin/order/detail/{no}        | 2019.07.30 | 1H           | 2019.07.30 | 40M      | link                                                         |
| 관리자메인진열상품리스트API   | GET<br />/api/admin/product/dpmain           | 2019.07.31 | 30M          | 2019.07.31 | 20M      | link                                                         |
| 관리자메인상품추가API         | PUT<br />/api/admin/product/dpmain           | 2019.07.31 | 30M          | 2019.07.31 | 15M      | link                                                         |
| 관리자메인상품삭제API         | DELETE<br />/api/admin/product/dpmain/delete | 2019.07.31 | 30M          | 2019.07.31 | 15M      | link                                                         |
| 관리자카테고리리스트API       | GET<br />/api/admin/category                 | 2019.07.31 | 30M          | 2019.07.31 | 20M      | link                                                         |
| 관리자Parent카테고리등록API   | PUT<br />/api/admin/category                 | 2019.07.30 | 30M          | 2019.07.30 | 40M      | link                                                         |
| 관리자Child카테고리등록API    | PUT<br />/api/admin/category/{no}            | 2019.07.30 | 30M          | 2019.07.30 | 15M      | link                                                         |
| 관리자Child카테고리삭제API    | DELETE<br />/api/admin/category/child/{no}   | 2019.07.31 | 30M          | 2019.07.31 | 30M      | link                                                         |
| 관리자Parent카테고리삭제API   | DELETE<br />/api/admin/category/parent/{no}  | 2019.07.31 | 30M          | 2019.07.31 | 40M      | link                                                         |
| 비회원주문내역API             | GET<br />/api/user/order/nomember            | 2019.07.31 | 30M          | 2019.07.31 | 20M      | link                                                         |
| 회원장바구니등록API           | PUT<br />/api/cart                           | 2019.07.31 | 1H           | 2019.07.31 | 1H       | link                                                         |
| 로그인API                     | POST<br />/api/user/login                    | 2019.07.31 | 30M          | 2019.07.31 | 30M      | link                                                         |



### ETC Todo

- 테스트 DB Column 구성
- jUnit init() 구성 : 테스트시 DB컬럼 초기화 작업 - (항상 깨끗한 테스트 환경)
- Spring Data Redis 테스트
  - Redis 설치 
  - Lettuce vs ~~Jedis~~
    - Lettuce Connector Configuration
  - 장바구니 : Redis 연동 테스트

------

### 참고 References

- http://blog.eomdev.com/java/2016/05/30/API-Gateway.html