- Request

  > - method : GET
  > - Params 

- Response

  > - Response Code : 200 : 성공
  >
  >   case. GET 데이터 성공
  >
  > - Response Code: 404 : 실패

- 동작 Code

  - AdminProductController.java 

  ```java
  	@ApiOperation(value = "get DP Main Products list", notes = "메인진열된 상품리스트 가져오기")
  	@GetMapping("/dpmain")
  	public JSONResult getDpMainProduct(){
  		List<ProductVo> list = adminProductService.getDpMainList();
  		return JSONResult.success(list);
  	}
  ```

  - AdminProductServiceImpl.java

  ```java
      @Override
      public List<ProductVo> getDpMainList() {
  
          return adminProductDao.getDpMainProductList();
      }
  ```

  

- TC Code

  AdminProductControllerTest.java

  ```java
  	@Test
  	public void testGetDpMainProductList() throws Exception {
  		ResultActions resultActions = mockMvc.perform(get("/api/admin/product/dpmain").contentType(MediaType.APPLICATION_JSON));
  
  		resultActions.andExpect(status().isOk())
  				.andDo(print())
  				.andExpect(jsonPath("$.result", is("success")));
  
  	}
  ```

- Query - Mybatis Mapper

  ```xml
  	<select id="getDpMainProductsList" resultMap="productResult">
  		select p.no, p.name, p.price, i.no as imageNo, i.url as imageUrl
  		from product p, product_image i
  		where p.no=i.product_no and p.dp_main='Y'
  	</select>
  ```

  

- Appendix.

  - 메인에 진열할 상품들을 가져온다.

