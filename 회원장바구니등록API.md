- Request

  > - method : PUT
  >
  > - Params 
  >
  >   cartVo:CartVo - 회원의 장바구니를 Redis에 저장하기 위한 데이터

- Response

  > - Response Code : 200 : 성공
  >
  >   case. PUT 데이터 성공
  >
  > - Response Code: 404 : 실패

- 동작 Code

  - CartController.java 

  ```java
  	@ApiOperation(value="add cart to Redis", notes = "회원 장바구니 정보 Redis 저장")
  	@ApiImplicitParams({
  		@ApiImplicitParam(name="vo", value="상품상세정보", required=true, dataType="CartVo", defaultValue="")
  	})
  	@PutMapping
  	public JSONResult addCart(@RequestBody CartVo vo) {
  
  		cartService.addCart(vo);
  
  
  		return JSONResult.success(vo);
  	}
  ```

  - CartServiceImpl.java

  ```java
      @Override
      public boolean addCart(CartVo vo) {
          // redis add
          cartRepository.save(vo);
          return false;
      }
  ```

  

- TC Code

  CartControllerTest.java

  ```java
  	@Test
  	public void testadd() throws Exception {
  
  		CartVo vo = new CartVo();
  		vo.setMemberNo(1L);
  
  		String productInfo = "6,19:";
  		vo.setProductInfo(productInfo);
  
  		ResultActions resultActions = mockMvc.perform(put("/api/cart").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
  
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("success")));
  
  	}
  ```

- Query - Mybatis Mapper

  ```xml
  <!-- Redis에 JPA 형식으로 데이터 저장 -->
  
  ```

  

- Appendix.

  - 회원의 장바구니 정보는 Redis에 저장한다.