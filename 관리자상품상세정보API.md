- Request

  > - method : GET
  > - Params
  >
  > no:Long:PathVariable - 상세정보를 가져올 상품의 번호

- Response

  > - Response Code : 200 : 성공
  >
  > case. 데이터 GET 성공
  >
  > - Response Code: 404 : 실패

- 동작 Code

  - AdminProductController.java 

  ```java
  	@ApiOperation(value = "get product's detail info by no", notes = "관리자 상품 상세정보 가져오기")
  	@ApiImplicitParam(name="no", value="상품번호", required = true, dataType = "long", defaultValue = "")
  	@GetMapping("/detail/{no}")
  	public JSONResult getDetailByNo(@PathVariable(value = "no") Long no) {
  
  		Map<String, Object> map = adminProductService.getDetailByNo(no);
  
  		return JSONResult.success(map);
  	}
  ```

  - AdminProductServiceImpl.java

  ```java
      @Override
      public Map<String, Object> getDetailByNo(Long no) {
          Map<String, Object> map = new HashMap<>();
  
          // 상품정보
          ProductVo productVo = adminProductDao.getProductByNo(no);
          map.put("productVo", productVo);
          // 상품상세정보
          List<ProductDetailVo> list = adminProductDao.getProductDetailByNo(no);
          map.put("productDetailList", list);
  
          // 상품의 옵션정보
          //todo: 옵션의 이름 가져오기
  
          return map;
      }
  ```

  

- TC Code

  AdminProductControllerTest.java

  ```java
  	@Test
  	public void testGetDetailByNo() throws Exception{
  		ResultActions resultActions = mockMvc.perform(get("/api/admin/product/detail/{no}", 1L).contentType(MediaType.APPLICATION_JSON));
  
  		resultActions.andExpect(status().isOk())
  				.andDo(print())
  				.andExpect(jsonPath("$.result", is("success")));
  	}
  ```

- Query - Mybatis Mapper

  ```xml
  	<select id="getProductByNo" parameterType="long" resultMap="productResult">
  		select p.no,
  			p.category_no as categoryNo,
  			p.code as code,
  			p.price as price,
  			p.description as description,
  			p.dp_main as dpMain,
  			p.name as name,
  			p.is_sell as isSell,
  			i.no as imageNo,
  			i.url as imageUrl
  		from product p, product_image i
  		where p.no=#{no }
  	</select>
  ```

  

- Appendix.

  - 상품 상세 정보를 조회하는 용도로 가져온다. 상품 업데이트 시에도, 이 정보를 이용하여 재고만 변경하는 형식으로 구현되어 있다. 

