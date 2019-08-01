- Request

  > - method : POST
  >
  > - Params 
  >
  >   dto:ProductAddDto - 상품의 재고를 수정하기 위해 사용하는 dto. 지금은 수량만 변경하기에 많은 정보는 필요 없지만 추후에 여러 데이터를 변경해야 할 경우를 위해 dto를 사용한다.

- Response

  > - Response Code : 200 : 성공
  >
  >   case1. 옵션있는 상품 변경
  >
  >   case2. 변경확인
  >
  >   case3. 옵션없는 상품 변경
  >
  >   case4. 변경확인
  >
  > - Response Code: 404 : 실패
  >
  >   case. Invalid 데이터

- 동작 Code

  - AdminProductController.java 

  ```java
  	@PostMapping
  	@ApiOperation(value = "modify product info by admin", notes = "상품정보 변경 : 수량")
  	@ApiImplicitParam(name="dto", value = "변경할 상품 정보", required = true, dataType = "ProductAddDto", defaultValue = "")
  	public JSONResult modify(@RequestBody ProductAddDto dto) {
  		//modify : 수량
  		adminProductService.updateProductStock(dto);
  
  
  		return JSONResult.success(dto);
  	}
  
  ```

  - AdminProductServiceImpl.java

  ```java
      @Override
      public boolean updateProductStock(ProductAddDto dto) {
          
          return adminProductDao.updateProductStock(dto);
      }
  ```

  

- TC Code

  AdminProductControllerTest.java

  ```java
  	@Rollback(true)
  	@Test
  	public void testModify() throws Exception {
  
  		// 재고만 변경 가능 // 옵션있는상품
  		ProductAddDto dto = adminProductDao.getProductDetailForModify(1L);
  
  		List<OptionStockVo> options = dto.getOptionStockVoList();
  		List<OptionStockVo> updated = new ArrayList<>();
  
  		for (int i=0 ; i<options.size() ; i++){
  			OptionStockVo vo = options.get(i);
  			vo.setStock(2000);
  			updated.add(vo);
  
  		}
  
  		dto.setOptionStockVoList(updated);
  
  		ResultActions resultActions = mockMvc.perform(post("/api/admin/product").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(dto)));
  
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("success")));
  
  
  		// 변경 확인
  		resultActions = mockMvc.perform(get("/api/admin/product/modifyform/{no}", 1L).contentType(MediaType.APPLICATION_JSON));
  
  		resultActions.andExpect(status().isOk())
  				.andDo(print())
  				.andExpect(jsonPath("$.result", is("success")));
  
  
  
  		//옵션없는상품
  		dto = adminProductDao.getProductDetailForModify(2L);
  		options = dto.getOptionStockVoList();
  		updated = new ArrayList<>();
  
  		for (int i=0 ; i<options.size() ; i++){
  			OptionStockVo vo = options.get(i);
  			vo.setStock(3000);
  			updated.add(vo);
  
  		}
  
  		dto.setOptionStockVoList(updated);
  
  		resultActions = mockMvc.perform(post("/api/admin/product").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(dto)));
  
  		resultActions.andExpect(status().isOk())
  				.andDo(print())
  				.andExpect(jsonPath("$.result", is("success")));
  	}
  
  ```

- Query - Mybatis Mapper

  ```xml
  	<update id="updateProductStock" parameterType="productadddto">
  		<foreach collection="optionStockVoList" item="item" index="index" separator=";">
  		update product_detail
  		set
  			stock=#{item.stock }
  			where no=#{item.productDetailNo }
  		</foreach>
  
  	</update>
  ```

  

- Appendix.

  - 현재는 시간상 재고변경만 가능하도록 구현하였다. 다른 정보를 변경하려면 추후에 추가구현한다.

