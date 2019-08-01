- Request

  > - method : DELETE
  >
  > - Params 
  >
  >   no:Long:PathVariable - 삭제할 카테고리 번호

- Response

  > - Response Code : 200 : 성공
  >
  >   case1. DELETE 성공
  >
  >   case2. DELETE 이후 데이터 확인
  >
  > - Response Code: 404 : 실패

- 동작 Code

  - AdminCategoryController.java 

  ```java
  	@ApiOperation(value = "delete child category", notes = "카테고리 삭제")
  	@ApiImplicitParams({
  		@ApiImplicitParam(name="no", value="삭제할 child 카테고리 번호", required=true, dataType="long", defaultValue="")
  	})
  	@DeleteMapping("/child/{no}")
  	public JSONResult deleteChild(@PathVariable(value = "no") Long no) {
  
  		adminCategoryService.deleteChild(no);
  
  		return JSONResult.success("success");
  	}
  
  ```

  - AdminCategoryServiceImpl.java

  ```java
      @Transactional
      @Override
      public boolean deleteChild(Long no) {
          // 1. 그 카테고리 번호의 상품들이 있다면, 미지정 상품으로 옮겨놓은 뒤, 삭제한다.
  
          // 1.1 삭제하려는 카테고리에 포함된 상품이 있는지 확인
          int count = productDao.getCountByCategoryNo(no);
          if (count > 0){
              //1.2 있다면 미지정으로 옮긴다.
              productDao.updateCategoryNoForDeleteCategory(no);
          }
          // 그 후 삭제처리한다.
  
          adminCategoryDao.deleteChild(no);
  
  
          return false;
      }
  ```

  

- TC Code

  AdminCategoryControllerTest.java

  ```java
  	@Rollback(true)
  	@Test
  	public void testDeleteChildCategory() throws Exception {
  		ResultActions resultActions = mockMvc.perform(delete("/api/admin/category/child/{no}", 1L).contentType(MediaType.APPLICATION_JSON));
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("success")));
  
  		resultActions = mockMvc.perform(get("/api/admin/category").contentType(MediaType.APPLICATION_JSON));
  		resultActions.andExpect(status().isOk())
  				.andDo(print())
  				.andExpect(jsonPath("$.result", is("success")));
  
  	}
  ```

- Query - Mybatis Mapper

  ```xml
  	<update id="updateCategoryNoForDelete" parameterType="long">
  		update product
  		set category_no=-1
  		where category_no=#{no }
  	</update>
  
  	<delete id="deleteChild" parameterType="long">
  		delete from category_child
  		where no=#{no }
  	</delete>
  ```

  

- Appendix.

  - child 카테고리를 삭제할 때, 카테고리 내에 상품이 존재한다면 미지정 카테고리로 이동 후 삭제한다.

