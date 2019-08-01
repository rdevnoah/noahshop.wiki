- Request

  > - method : GET
  >
  > - Params 
  >
  >   code:String - 주문조회할 주문코드
  >
  >   password:String - 주문조회할 주문의 주문비밀번호

- Response

  > - Response Code : 200 : 성공
  >
  >   case. GET 데이터 성공
  >
  > - Response Code: 404 : 실패

- 동작 Code

  - MemberController.java 

  ```java
  	@ApiOperation(value = "get order by no member", notes = "비회원 주문내역 보기")
  	@ApiImplicitParams({
  			@ApiImplicitParam(name = "code", value = "주문코드번호", required = true, dataType = "String", defaultValue = ""),
  			@ApiImplicitParam(name = "password", value = "주문비밀번호", required = true, dataType = "String", defaultValue = "")
  	})
  	@GetMapping("/order/nomember")
  	public JSONResult getOrderByNoMember(String code, String password){
  
  		OrderVo vo = memberService.getOrderByNoUser(code, password);
  
  		return JSONResult.success(vo);
  	}
  ```

  - MemberServiceImpl.java

  ```java
  	@Override
  	public OrderVo getOrderByNoUser(String code, String password) {
  		Map<String, Object> map = new HashMap<>();
  		map.put("code", code);
  		map.put("password", password);
  		return memberDao.getOrderByNoMember(map);
  	}
  ```

  

- TC Code

  MemberControllerTest.java

  ```java
  	@Test
  	public void testGetOrderByNoUser() throws Exception {
  
  		ResultActions resultActions = mockMvc.perform(get("/api/user/order/nomember").contentType(MediaType.APPLICATION_JSON)
  														.param("code", "sampleordercode3")
  														.param("password", "비밀번호1"));
  
  		resultActions.andExpect(status().isOk())
  				.andDo(print())
  				.andExpect(jsonPath("$.result", is("success")));
  	}
  
  ```

- Query - Mybatis Mapper

  ```xml
  	<select id="getOrderByNoMember" parameterType="map" resultType="ordervo">
  		select o.no, o.order_code as orderCode, o.address, o.payment, o.price, o.status, d.status as deliveryStatus
  		from "order" o, delivery d
  		where o.no=d.no and o.order_code=#{code } and o.password=#{password }
  	</select>
  
  ```

  

- Appendix.

  - 비회원은 주문조회할 때 두개의 식별자가 필요하다. 
    - 주문코드
    - 주문 비밀번호