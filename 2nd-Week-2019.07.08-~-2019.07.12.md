## 2nd Week. 2019.07.08 ~ 2019.07.12

#### 과제

> 1. ERD를 실제 DB에 Table로 적용하기
>
> 2. BackEnd API 구현
>
>    ㄴ API 사양 관리는 Swagger로 한다. API목록을 Swagger-ui로 표현한다.
>
>    ㄴ TDD로 기능구현 할 수 있는 환경을 세팅한다.
>
> 3. 더욱 세부적인 사용자 시나리오를 작성한다.
>
>    ㄴ TDD의 관점으로 개발할 때 활용 할 수 있는 시퀀스 다이어그램을 활용한다.

#### 목표

1. BackEnd의 모든 기능을 Redirect, Forward, API 상관없이 모두 API화 한다.
   - Controller의 역할에 충실한 테스트
2. API화한 모든 Controller의 Method는 Test를 진행한다.
   - 연결 테스트와 View로부터 제대로 제이터를 받는지, 결과값을 다시 View로 제대로 돌려주는지 테스트한다.
3. 시나리오에 기반한 시퀀스 다이어그램을 작성한다.



#### 계획

> 1. swagger로 API목록 정의(사용자 시나리오에 기반한, 혹은 필수기능에 기반한)
> 2. 각 API별로 필요한 BackEnd 테스트를 간단히 만들어둔다.
> 3. 틀을 만들어 두었으면, TDD에 활용할 수 있는 시나리오를 정리한다.

_ _ _



## Progress

### ERD를 실제 DB에 Table로 적용하기

- 지난주에 작성한 ERD를 physical model로 변환하였다.

  ![Erd_physical](https://github.com/rdevnoah/noahshop/blob/master/images/ERD_physical.png?raw=true)



- 사용 RDB 

  - 실제 Linux 환경의 DB : Postgresql

  - 테스트용 MacOS DB : Postgresql

  두 환경 모두 아래와 같이 동일한 테이블을 갖는다.

  ![DB_table](https://github.com/rdevnoah/noahshop/blob/master/images/DB_Tables.png?raw=true)

- Database name : mall

- User : mall



------

#####  

### BackEnd API 구현

- BackEnd API 관리와 사양관리를 위해 Swagger를 사용한다. 

- TDD를 할 수 있는 환경을 세팅한다.

  - Controller에서 각 request와 response마다 필요한 데이터, 보내야할 데이터를 제대로 transfer 할 수 있는지 테스트 하기 위해 **모든 Controller의 기능을 API화** 한다. (설령, redirect,forward해야 하는 경우에도.)

    - API화 함으로써 요청에 대한 테스트, 데이터에 대한 꼼꼼하게 진행하고, 추후에 rediret나 forward해야 하는 경우 간단한 수정을 통해 변경이 가능하다.

    모든 메소드는 리턴 타입이 JSONResult 타입이다.

  - 테스트용 요청을 만들기 위해 **MockMVC** 를 활용한다. 

  - 아래는 MemberControllerTest.java의 샘플코드이다. 

    ```java
    @Test
    public void testJoin() throws Exception {
    
    		// checkId
      ResultActions resultActions = mockMvc.perform(get("/api/user/checkId/{id}","aaaa").contentType(MediaType.APPLICATION_JSON));
    
    		resultActions.andExpect(status().isOk()).andDo(print()).andExpect(jsonPath("$.result", is("success")));
    
    		// insert member (invalid data)
      MemberVo vo = new MemberVo(null, "asdfasdf", "asdf", "aaa", "1123412313", "asdfasdfasdfasdf", "asdfasf@asdfas.com", null, null);
      
      resultActions = mockMvc.perform(put("/api/user").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
      resultActions.andExpect(status().isOk()).andDo(print()).andExpect(jsonPath("$.result", is("fail"))).andExpect(jsonPath("$.message", is("invalid Data")));
    
    		// insert member (valid data)
      vo = new MemberVo(null, "asdfasfasdf", "ajskdlfjg", "aaa", "1123412313", "asdfasdfasdfasdf", "asdfasf@asdfas.com", null, null);
      
      resultActions = mockMvc.perform(put("/api/user").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
      resultActions.andExpect(status().isOk()).andDo(print()).andExpect(jsonPath("$.result", is("success")));
    ```

    - MockMVC를 이용해 각 RequestMethod(get, post, put, delete)의 요청을 만들어 전송하고, 데이터가 필요한 경우 pathVariable, 혹은 RequestBody에 실어 보낸다.

  - 아래는 실제 TDD를 진행하며 만든 MemberController 중 `join`의 틀이다.

    ```java
    @ApiOperation(value = "join", notes = "회원가입 처리")
    	@ApiImplicitParams({
    			@ApiImplicitParam(name = "vo", value = "회원정보", required = true, dataType = "MemberVo", defaultValue = "") })
    	@PutMapping
    	public JSONResult join(@RequestBody @Valid MemberVo vo, BindingResult result) {
    		if (result.hasErrors()) {
    			// 에러 메세지 확인
    			List<ObjectError> list = result.getAllErrors();
    			for (ObjectError error : list) {
    				System.out.println("Validation Error : " + error);
    			}
    			return JSONResult.fail("invalid Data");
    		}
    
    		// add service (add member + add salt + add key)
    		// MemberVo authVo = memberService.join(vo);
    
    		return JSONResult.success("return:join");
    	}
    ```

    - 각 필요한 Service 로직과 Repository 로직을 구상하면서 테스트를 진행하였다. 
    - 지금은 모든 결과값을 `JSONResult.success(data);` 로 보내며, `data`  의 경우 Test 코드에서 print() 하였을 때 확인 할 수 있도록 적절한 값을 입력하였다. 

#### Swagger를 통한 URL 명세

TDD를 진행하며, 위의 MemberController의 `join` 과 같이 Controller의 틀을 만들어두었고, 모든 Controller는 대응하는 ControllerTest.java 클래스를 통해 테스트를 request, response 테스트를 진행하였다.

- Controller

![Controller](https://github.com/rdevnoah/noahshop/blob/master/images/controller.png?raw=true)

- ControllerTest

![ControllerTest](https://github.com/rdevnoah/noahshop/blob/master/images/controllerTest.png?raw=true)



- **Controller 명세 과정**

  1. Test에서 MockMvc를 통해 원하는 Url의 요청을 만든다.

     ```java
     mockMvc.perform(post("url")
     ```

  2. url에 mapping 된 메소드가 없기에 에러가 난다. Controller에서 mapping하는 메소드를 작성한다.

     ```java
     @PostMapping
     public JSONResult method(){
       ...
     }
     ```

  3. Test에서 status 200을 확인하고, 컨트롤러 메소드의 역할에 필요한 데이터를 같이 보낸다.

     ```java
     1. mockMvc.perform(post("url/{no}")) //pathVariable
     2. new Gson().toJson(vo) // RequestBody
     ```

  4. Controller에서 데이터를 제대로 받는지 확인하기 위해 그 데이터를 그대로 보내준다.

     ```java
     @PostMapping("/{no}")
     public JSONResult method(@PathVariable(value="no") Long no){
     	//필요한 로직 주석처리
       return JSONResult.success(no);
     }
     ```

  5. Test에서 보낸 데이터가 제대로 돌아왔는지 확인한다.

     ```java
     andExpect(jsonPath("$.data", is(2)));
     ```

- 위의 과정을 각 Controller와 method마다 반복하며 각 API를 다음과 같이 정의하였다.

  - Controller 목록

    ![controller API](https://github.com/rdevnoah/noahshop/blob/master/images/ControllerAPI.png?raw=true)

  - 각 Controller API 명세

    - AdminCategoryControllerAPI

      ![adminCategoryController](https://github.com/rdevnoah/noahshop/blob/master/images/adminCategoryController.png?raw=true)

    - AdminOptionControllerAPI

      ![AdminOptionController](https://github.com/rdevnoah/noahshop/blob/master/images/adminOptionController.png?raw=true)

    - AdminProductControllerAPI

      ![AdminProductController](https://github.com/rdevnoah/noahshop/blob/master/images/adminProductController.png?raw=true)

    - CartControllerAPI

      ![CartController](https://github.com/rdevnoah/noahshop/blob/master/images/cartController.png?raw=true)

    - MemberControllerAPI

      ![MemberController](https://github.com/rdevnoah/noahshop/blob/master/images/memberController.png?raw=true)

    - OrderControllerAPI

      ![OrderController](https://github.com/rdevnoah/noahshop/blob/master/images/orderController.png?raw=true)

    - ProductControllerAPI

      ![ProductController](https://github.com/rdevnoah/noahshop/blob/master/images/productController.png?raw=true)





#### 각 API의 MockMVC를 활용한 테스트 결과

- TDD를 통해 하나의 테스트가 완료되면, src/test의 모든 test를 한번에 진행하고 모두 통과하는지 확인한다.

- MockMVC 를 통한 Controller 테스트의 경우 단순히 연결, 독립적인 데이터의 송.수신을 테스트하였기 때문에 문제에 부딪히거나 크게 어려움을 겪진 않았다.

- Controller의 mapping되는 메소드가 하나 생길 때 마다, `@Test` 메소드 또한 대응되게 추가하여 진행하였다.

  ![testResult](https://github.com/rdevnoah/noahshop/blob/master/images/junitTest.png?raw=true)





------



### 시나리오에 기반한 시퀀스 다이어그램

- 필수 기능의 1차 시나리오 시퀀스

  1. 관리자 : 고객목록 - 고객검색

     ![1](https://github.com/rdevnoah/noahshop/blob/master/sequences/sequence_%EA%B4%80%EB%A6%AC%EC%9E%90%EA%B3%A0%EA%B0%9D%EB%AA%A9%EB%A1%9D%EA%B3%A0%EA%B0%9D%EA%B2%80%EC%83%89.png?raw=true)

  2. 관리자 : 메인진열목록 - 메인진열삭제 - 상품검색 - 메인진열추가 

     ![2](https://github.com/rdevnoah/noahshop/blob/master/sequences/sequence_%EA%B4%80%EB%A6%AC%EC%9E%90%EB%A9%94%EC%9D%B8%EC%A7%84%EC%97%B4%EB%AA%A9%EB%A1%9D%EB%A9%94%EC%9D%B8%EC%A7%84%EC%97%B4%EC%82%AD%EC%A0%9C%EC%83%81%ED%92%88%EA%B2%80%EC%83%89%EB%A9%94%EC%9D%B8%EC%A7%84%EC%97%B4%EC%B6%94%EA%B0%80.png?raw=true)

  3. 관리자 : 상품목록 - 상품검색

     ![3](https://github.com/rdevnoah/noahshop/blob/master/sequences/sequence_%EA%B4%80%EB%A6%AC%EC%9E%90%EC%83%81%ED%92%88%EB%AA%A9%EB%A1%9D%EC%83%81%ED%92%88%EA%B2%80%EC%83%89.png?raw=true)

  4. 관리자 : 주문내역목록 - 주문내역검색(검색옵션별)

     ![4](https://github.com/rdevnoah/noahshop/blob/master/sequences/sequence_%EA%B4%80%EB%A6%AC%EC%9E%90%EC%A3%BC%EB%AC%B8%EB%AA%A9%EB%A1%9D%EC%A3%BC%EB%AC%B8%EA%B2%80%EC%83%89.png?raw=true)

  5. 관리자 : 카테고리등록 - 상품등록

     ![5](https://github.com/rdevnoah/noahshop/blob/master/sequences/sequence-%EA%B4%80%EB%A6%AC%EC%9E%90%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC%EB%93%B1%EB%A1%9D%EC%83%81%ED%92%88%EB%93%B1%EB%A1%9D.png?raw=true)

  6. 회원/비회원 : 메인화면

     ![6](https://github.com/rdevnoah/noahshop/blob/master/sequences/sequence_%EB%A9%94%EC%9D%B8%ED%99%94%EB%A9%B4.png?raw=true)

  7. 회원/비회원 : 상품검색

     ![7](https://github.com/rdevnoah/noahshop/blob/master/sequences/sequence_%EC%83%81%ED%92%88%EA%B2%80%EC%83%89.png?raw=true)

  8. 회원/비회원 : 상품상세보기 - 장바구니담기 - 장바구니삭제 - 장바구니주문 - 주문결제

     ![8](https://github.com/rdevnoah/noahshop/blob/master/sequences/sequence_%EC%83%81%ED%92%88%EC%83%81%EC%84%B8%EB%B3%B4%EA%B8%B0%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EB%8B%B4%EA%B8%B0%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EC%82%AD%EC%A0%9C%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EC%A3%BC%EB%AC%B8%EC%A3%BC%EB%AC%B8%EA%B2%B0%EC%A0%9C.png?raw=true)

  9. 회원/비회원 : 상품상세보기 - 주문결제

     ![9](https://github.com/rdevnoah/noahshop/blob/master/sequences/sequence_%EC%83%81%ED%92%88%EC%83%81%EC%84%B8%EB%B3%B4%EA%B8%B0%EC%A3%BC%EB%AC%B8.png?raw=true)

  10. 비회원 : 회원가입

      ![10](https://github.com/rdevnoah/noahshop/blob/master/sequences/sequence_%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85.png?raw=true)

  11. 회원 : 회원정보수정

      ![11](https://github.com/rdevnoah/noahshop/blob/master/sequences/sequence_%ED%9A%8C%EC%9B%90%EC%A0%95%EB%B3%B4%EC%88%98%EC%A0%95.png?raw=true)

  12. 비회원 : 주문내역조회

      ![12](https://github.com/rdevnoah/noahshop/blob/master/sequences/sequence-%EB%B9%84%ED%9A%8C%EC%9B%90%EC%A3%BC%EB%AC%B8%EB%82%B4%EC%97%AD%EC%A1%B0%ED%9A%8C.png?raw=true)

  13. 회원 : 주문내역조회

      ![13](https://github.com/rdevnoah/noahshop/blob/master/sequences/sequence-%ED%9A%8C%EC%9B%90%EC%A3%BC%EB%AC%B8%EB%82%B4%EC%97%AD%EC%A1%B0%ED%9A%8C.png?raw=true)

  



### To do

- Exception 처리
- 각 시나리오 조합한 Scene 여러개 준비
- Local환경의 TestDB의 각 테이블마다 Test Data 준비