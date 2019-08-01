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
  	@ApiOperation(value = "delete parent category", notes = "카테고리 삭제")
  	@ApiImplicitParams({
  			@ApiImplicitParam(name="no", value="삭제할 parent 카테고리 번호", required=true, dataType="long", defaultValue="")
  	})
  	@DeleteMapping("/parent/{no}")
  	public JSONResult deleteParent(@PathVariable(value = "no") Long no) {
  
  		adminCategoryService.deleteParent(no);
  
  		//카테고리 상품 미지정 카테고리로 이동
  
  		return JSONResult.success("success");
  	}
  ```

  - AdminCategoryServiceImpl.java

  ```java
      @Transactional
      @Override
      public boolean deleteParent(Long no) {
          // 1. child category가 있으면, child Category에 포함된 상품들 모두 미지정상품으로 이동
          List<Long> childNo = adminCategoryDao.getChildCategoryByParentNo(no);
          if (childNo.size() != 0){
              productDao.updateCategoryNoForDeleteParentCategory(childNo);
          }
          
          // 2. 그 후 child category 삭제.
          adminCategoryDao.deleteChildList(no);
  
          // 3. 그 후 parent 삭제
          adminCategoryDao.deleteParent(no);
  
          return false;
      }
  ```

  

- TC Code

  AdminCategoryControllerTest.java

  ```java
  	@Rollback(true)
  	@Test
  	public void testDeleteParentCategory() throws Exception {
  		ResultActions resultActions = mockMvc.perform(delete("/api/admin/category/parent/{no}", 1L).contentType(MediaType.APPLICATION_JSON));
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
  	<select id="getChildCategoryByParentNo" parameterType="long" resultType="long">
  		select no from category_child
  		where category_parent_no=#{no }
  
  	</select>
  
  	<update id="updateCategoryNoForDeleteParentCategory" parameterType="map">
  		<foreach collection="noList" item="item" index="index" separator=";">
  			update product
  			set category_no=-1
  			where category_no=#{item }
  		</foreach>
  
  	</update>
  
  	<delete id="deleteChildCategoryByParentNo" parameterType="long">
  		delete from category_child
  		where category_parent_no=#{no }
  	</delete>
  
  	<delete id="deleteParent" parameterType="long">
  		delete from category_parent
  		where no=#{no }
  	</delete>
  
  ```

  

- Appendix.

  - parent 카테고리는 다음과 같은 과정이 필요하다.

    1. child가 존재한다면

       1.1 child 내의 상품들을 모두 미지정으로 옮기고

       1.2 child를 삭제한다.

    2. 이후 자신을 삭제한다.

