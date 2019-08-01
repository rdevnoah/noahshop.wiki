- Request

  > - method : GET
  > - Params 
  >
  > no:Long:PathVariable - 카테고리별로 상품을 가져오기 위한 카테고리 번호

- Response

  > - Response Code : 200 : 성공
  >
  > case. 데이터 GET 성공
  >
  > - Response Code: 404 : 실패

- 동작 Code

  - ProductController.java 

  ```java
  	@ApiOperation(value="get product List by CategoryNo", notes = "카테고리별 상품 리스트 가져오기")
  	@ApiImplicitParams({
  			@ApiImplicitParam(name="categoryNo", value="카테고리번호", required=true, dataType="long", defaultValue="")
  	})
  	@GetMapping("/{categoryNo}")
  	public JSONResult getListByCategoryNo(@PathVariable(value = "categoryNo") Long categoryNo){
  
  		Map<String, Object> map = productService.getListByCategoryNo(categoryNo);
  
  		return JSONResult.success(map);
  	}
  ```

  - ProductServiceImpl.java

  ```java
      @Transactional
      @Override
      public Map<String, Object> getListByCategoryNo(Long categoryNo) {
          Map<String, Object> map = new HashMap<>();
          List<ProductVo> productList = productDao.getProductListByCategoryNo(categoryNo);
          map.put("productList", productList);
  
          List<CategoryVo> categoryList = categoryDao.getCategory();
          map.put("categoryList", categoryList);
  
          return map;
      }
  ```

  

- TC Code

  ProductControllerTest.java

  ```java
  	@Test
  	public void testGetByCategoryNo() throws Exception {
  		ResultActions resultActions = mockMvc.perform(get("/api/product/{categoryNo}", 2L).contentType(MediaType.APPLICATION_JSON));
  
  		resultActions.andExpect(status().isOk())
  					 .andDo(print());
  	}
  ```

- Query - Mybatis Mapper

  ```xml
  	<select id="getProductListByCategoryNo" resultMap="productResult">
  		select p.no, p.name, p.price, i.no as image_no, i.url as image_url
  		from product p, product_image i
  		where p.no=i.product_no and p.is_sell='Y' and p.category_no=#{categoryNo }
  	</select>
  
  	<select id="getCategoryList" resultMap="categoryResult">
  		select cp.no, cp.name, cc.no as child_no, cc.name as child_name
  		from category_parent cp, category_child cc
  		where cp.no=cc.category_parent_no
  	</select>
  ```

  

- Appendix.

  - 카테고리별로 상품의 검색은 child_category의 번호로 검색한다.