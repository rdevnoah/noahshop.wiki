- Request

  > - method : GET
  > - Params 
  >
  > no:Long:PathVariable - 주문내역 목록을 가져올 회원번호

- Response

  > - Response Code : 200 : 성공
  >
  > case. 데이터 GET 성공
  >
  > - Response Code: 404 : 실패

- 동작 Code

  - MemberController.java 

  ```java
  	@ApiOperation(value = "get order List by Member_id", notes = "회원 주문내역 보기")
  	@ApiImplicitParams({
  			@ApiImplicitParam(name = "no", value = "회원 번호", required = true, dataType = "Long", defaultValue = "")
  	})
  	@GetMapping("/orderlist/{no}")
  	public JSONResult getOrderList(@PathVariable(value = "no") Long no){
  
  		List<OrderVo> orderList = memberService.getOrderListById(no);
  
  		return JSONResult.success(orderList);
  	}
  ```

  - MemberServiceImpl.java

  ```java
      @Override
      public List<OrderVo> getOrderListById(Long no) {
          List<OrderVo> orderList = memberDao.getOrderListById(no);
  		return orderList;
      }
  ```

  

- TC Code

  ProductControllerTest.java

  ```java
  	@Test
  	public void testGetOrderList() throws Exception {
  		ResultActions resultActions = mockMvc.perform(get("/api/user/orderlist/{no}", 1L).contentType(MediaType.APPLICATION_JSON));
  
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("success")));
  	}
  ```

- Query - Mybatis Mapper

  ```xml
  	<select id="getOrderListById" parameterType="long" resultType="ordervo">
  		select o.no, o.order_code as orderCode, o.address, o.payment, o.price, o.status, d.status as deliveryStatus
  		from "order" o, delivery d
  		where o.no=d.no and o.member_no=#{no }
  	</select>
  ```

  

- Appendix.

  - 상세 정보가 아닌, 목록을 표현하기 위해 order테이블의 정보와 delivery 테이블의 배송정보를 가져온다.