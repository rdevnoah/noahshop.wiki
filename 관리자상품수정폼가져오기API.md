- Request

  > - method : GET
  >
  > - Params 
  >
  >   no:Long:PathVariable - 상품 수정 폼에 미리 입력할 상품 정보

- Response

  > - Response Code : 200 : 성공
  >
  >   case1. 옵션이 존재하지 않는 상품
  >
  >   case2. 옵션이 존재하는 상품
  >
  > - Response Code: 404 : 실패

- 동작 Code

  - AdminProductController.java 

  ```java
  	@ApiOperation(value = "get product's detail for modify form", notes = "수정하기 위해 상품 정보 가져오기")
  	@ApiImplicitParam(name="no", value="상품번호", required = true, dataType = "long", defaultValue = "")
  	@GetMapping("/modifyform/{no}")
  	public JSONResult modifyForm(@PathVariable(value = "no") Long no) {
  
  		ProductAddDto dto = adminProductService.getProductDetailForModify(no);
  		return JSONResult.success(dto);
  	}
  ```

  - AdminProductServiceImpl.java

  ```java
      @Override
      public ProductAddDto getProductDetailForModify(Long no) {
          ProductAddDto dto = adminProductDao.getProductDetailForModify(no);
          return dto;
      }
  ```

  

- TC Code

  AdminProductControllerTest.java

  ```java
  	@Test
  	public void testModifyForm() throws Exception{
  		//옵션 존재 상품
  		ResultActions resultActions = mockMvc.perform(get("/api/admin/product/modifyform/{no}", 1L).contentType(MediaType.APPLICATION_JSON));
  
  		resultActions.andExpect(status().isOk())
  				.andDo(print())
  				.andExpect(jsonPath("$.result", is("success")));
  
  
  		//옵션 없는 단일상품
  		resultActions = mockMvc.perform(get("/api/admin/product/modifyform/{no}", 2L).contentType(MediaType.APPLICATION_JSON));
  
  		resultActions.andExpect(status().isOk())
  				.andDo(print())
  				.andExpect(jsonPath("$.result", is("success")));
  	}
  ```

- Query - Mybatis Mapper

  ```xml
  	<select id="getProductDetailForModify" parameterType="long" resultMap="productModifyResult">
  		select
  
  			   a.name,
  	   		   a.price,
  	   		   a.description,
  	   		   a.dpMain,
  	   		   a.isSell,
  	   		   a.imageUrl,
  	   		   a.imageNo,
  	   		   a.stock,
  	   		   a.productDetailNo,
  	   		   a.optionChild1No,
  	   		   a.optionChild2No,
  	   		   (select name from option_child where no=a.optionChild1No) as optionChild1Name,
  	   		   (select name from option_child where no=a.optionChild2No) as optionChild2Name
  		from   (select p.name as name,
  			   		   p.price as price,
  			   		   p.description as description,
  			   		   p.dp_main as dpMain,
  			   		   p.is_sell as isSell,
  			   		   i.url as imageUrl,
  			   		   i.no as imageNo,
  			   		   pd.stock as stock,
  			   		   pd.no as productDetailNo,
  			   		   pd.option_child1_no as optionChild1No,
  			   		   pd.option_child2_no as optionChild2No
  				from product p, product_detail pd, option_child oc, product_image i
  				where p.no=pd.product_no
  					and pd.option_child1_no=oc.no
  					and i.product_no=p.no
  					and p.no=#{no }) a
  	</select>
  ```

  

- Appendix.

  - 여러 테이블에 흩어져서 저장되어 있는 상품 상세정보를 가져오기 위해 여러 테이블을 조인하고, 상품 이름 하나를 가져오기 위해 결과값에서 다시 option_child 테이블과 조인하여 이름까지 입력한다.

