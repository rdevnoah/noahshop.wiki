- Request

  > - method : PUT
  >
  > - Params 
  >
  >   vo:CategoryVo - 등록할 카테고리 정보

- Response

  > - Response Code : 200 : 성공
  >
  >   case. GET 성공
  >
  > - Response Code: 404 : 실패
  >
  >   case. Invalid 데이터

- 동작 Code

  - AdminCategoryController.java 

  ```java
  	@ApiOperation(value = "add parent category", notes = "상위 카테고리 등록")
  	@ApiImplicitParams({
  		@ApiImplicitParam(name="vo", value="카테고리", required=true, dataType="CategoryVo", defaultValue="")
  	})
  	@PutMapping
  	public JSONResult add(@RequestBody @Valid CategoryVo vo, BindingResult result) {
  		
  		if (result.hasErrors()) {
  			// 에러 메세지 확인
  			List<ObjectError> list = result.getAllErrors();
  			for (ObjectError error : list) {
  				System.out.println("Validation Error : " + error);
  				return JSONResult.fail("invalid Data");
  			}
  		}
  
  		vo = adminCategoryService.addParentCategory(vo);
  		return JSONResult.success(vo);
  	}
  ```

  - AdminCategoryServiceImpl.java

  ```java
      @Override
      public CategoryVo addParentCategory(CategoryVo vo) {
          return adminCategoryDao.addParentCategory(vo);
      }
  ```

  

- TC Code

  AdminCategoryControllerTest.java

  ```java
  	@Rollback(true)
  	@Test
  	public void testAdd() throws Exception {
  
  		// check parent Category Add
  		CategoryVo vo = new CategoryVo();
  		vo.setName("TOP");
  		ResultActions resultActions = mockMvc.perform(put("/api/admin/category").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("success")))
  					 .andExpect(jsonPath("$.data.name", is("TOP")));
  
  
  		// check Validation
  		vo.setName(null);
  		resultActions = mockMvc.perform(put("/api/admin/category").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("fail")));
  
  		// check child Category Add
  		vo.setName("나시");
  		resultActions = mockMvc.perform(put("/api/admin/category/{no}", 1L).contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("success")))
  					 .andExpect(jsonPath("$.data.name", is("나시")));
  	}
  ```

- Query - Mybatis Mapper

  ```xml
  	<insert id="insertParent" parameterType="categoryvo">
  		insert into category_parent values (nextval('category_parent_no_seq') , #{name })
  		<selectKey resultType="long" keyProperty="no" order="AFTER">
  			select currval('category_parent_no_seq')
  		</selectKey>
  
  	</insert>
  
  ```

  

- Appendix.

  - parent는 child보다 먼저 등록되어야 한다.

