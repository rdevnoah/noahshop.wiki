- Request

  > - method : GET
  > - Params

- Response

  > - Response Code : 200 : 성공
  >
  > case. 데이터 GET 성공
  >
  > - Response Code: 404 : 실패

- 동작 Code

  - AdminProductController.java 

  ```java
  	@ApiOperation(value = "get product list by admin", notes = "관리자 상품 리스트")
  	@GetMapping("/list")
  	public JSONResult getProductList() {
  
  		List<ProductVo> list = adminProductService.getList();
  		// delete 처리
  		return JSONResult.success(list);
  	}
  
  ```

  - AdminProductServiceImpl.java

  ```java
      @Override
      public List<ProductVo> getList() {
  
          return adminProductDao.getList();
      }
  ```

  

- TC Code

  AdminMemberControllerTest.java

  ```java
  	@Test
  	public void testGetList() throws Exception{
  		ResultActions resultActions = mockMvc.perform(get("/api/admin/product/list").contentType(MediaType.APPLICATION_JSON));
  
  		resultActions.andExpect(status().isOk())
  				.andDo(print())
  				.andExpect(jsonPath("$.result", is("success")));
  	}
  ```

- Query - Mybatis Mapper

  ```xml
  	<select id="getList" resultType="productvo">
  		select p.no, p.name, p.price, i.no as imageNo, i.url as imageUrl
  		from product p, product_image i
  		where p.no=i.product_no
  		order by p.reg_date
  	</select>
  ```

  

- Appendix.

  - 상품 관리를 위해 상품 리스트를 가져온다.

