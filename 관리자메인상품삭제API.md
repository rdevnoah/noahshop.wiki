- Request

  > - method : DELETE
  >
  > - Params 
  >
  >   noList:List<Long> - 메인진열에 추가할 상품 리스트

- Response

  > - Response Code : 200 : 성공
  >
  >   case1. DELETE 데이터 테스트
  >
  >   case2. DELETE 성공여부 확인
  >
  > - Response Code: 404 : 실패

- 동작 Code

  - AdminProductController.java 

  ```java
  	@ApiOperation(value = "delete DP Main Products list", notes = "메인진열 상품 제거하기")
  	@ApiImplicitParam(name="noList", value = "추가할 상품 번호 리스트", required = true, dataType = "List", defaultValue = "")
  	@DeleteMapping("/dpmain")
  	public JSONResult deleteDpMainProduct(@RequestBody List<Long> noList){
  		adminProductService.deleteDpMainProduct(noList);
  
  
  		return JSONResult.success(noList);
  	}
  ```

  - AdminProductServiceImpl.java

  ```java
      @Override
      public boolean deleteDpMainProduct(List<Long> noList) {
          Map<String, Object> map = new HashMap<>();
          map.put("noList", noList);
          return adminProductDao.deleteDpMainProduct(map);
      }
  ```

  

- TC Code

  AdminProductControllerTest.java

  ```java
  	@Rollback(true)
  	@Test
  	public void testDeleteDpMainProduct() throws Exception{
  		List<Long> noList = new ArrayList<>();
  		noList.add(9L);
  
  		ResultActions resultActions = mockMvc.perform(delete("/api/admin/product/dpmain").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(noList)));
  
  		resultActions.andExpect(status().isOk())
  				.andDo(print())
  				.andExpect(jsonPath("$.result", is("success")));
  
  		//check
  		resultActions = mockMvc.perform(get("/api/admin/product/dpmain").contentType(MediaType.APPLICATION_JSON));
  
  		resultActions.andExpect(status().isOk())
  				.andDo(print())
  				.andExpect(jsonPath("$.result", is("success")));
  	}
  ```

- Query - Mybatis Mapper

  ```xml
  	<update id="deleteDpMainProduct" parameterType="map">
  		<foreach collection="noList" item="item" index="index" separator=";">
  			update product set dp_main='N'::dp_main where no=#{item }
  		</foreach>
  	</update>
  
  ```

  

- Appendix.

  - 추후 메인에 진열 취소할 상품은 사용자가 여러개를 선택한 뒤 보내므로, `foreach`를 통해 쿼리가 반복수행되게 한다. 

