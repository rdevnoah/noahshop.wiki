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

  - MainController.java 

  ```java
  	@ApiOperation(value="get main page", notes = "메인화면 가져오기")
  	@GetMapping
  	public JSONResult main() {
  		Map<String, Object> map = mainService.getMain();
  		return JSONResult.success(map);
  	}
  ```

  - MainServiceImpl.java

  ```java
      @Override
      public Map<String, Object> getMain() {
  
          Map<String, Object> map = new HashMap<>();
  
          //진열상품
          List<ProductVo> mainProduct = productDao.getMainProduct();
          map.put("mainProductList", mainProduct);
  
          //나머지 상품
          List<ProductVo> productList = productDao.getProductList();
          map.put("productList", productList);
          //카테고리목록
          List<CategoryVo> categoryList = categoryDao.getCategory();
          map.put("categoryList", categoryList);
          return map;
      }
  ```

  

- TC Code

  MainControllerTest.java

  ```java
  	@Test
  	public void testgetMain() throws Exception {
  		ResultActions resultActions = mockMvc.perform(get("/").contentType(MediaType.APPLICATION_JSON));
  
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("success")));
  		
  		resultActions = mockMvc.perform(get("").contentType(MediaType.APPLICATION_JSON));
  
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("success")));
  	}
  ```

- Query - Mybatis Mapper

  ```xml
  	<select id="getMainProduct" resultMap="productResult">
  		select p.no, p.name, p.price, i.no as image_no, i.url as image_url
  		from product p, product_image i
  		where p.no=i.product_no and p.dp_main='Y' and p.is_sell='Y'
  	</select>
  
  	<select id="getProductList" resultMap="productResult">
  		select p.no, p.name, p.price, i.no as image_no, i.url as image_url
  		from product p, product_image i
  		where p.no=i.product_no and p.dp_main='N' and p.is_sell='Y'
  		order by p.reg_date
  	</select>
  
  	<select id="getList" resultMap="categoryResult">
  		select cp.no, cp.name, cc.no as child_no, cc.name as child_name
  		from category_parent cp, category_child cc
  		where cp.no=cc.category_parent_no
  	</select>
  ```

  

- Appendix.

  - 관리자가 메인 진열한 상품 가져오기, 그 이후 모든 상품 등록일 순서대로 가져오기, 카테고리 목록 가져오기.