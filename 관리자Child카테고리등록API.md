- Request

  > - method : PUT
  >
  > - Params 
  >
  >   vo:CategoryVo - 등록할 카테고리 정보
  >
  >   no:Long:PathVariable - 어떤 상위 카테고리에 포함되는지를 위한 상위 카테고리 번호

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
  	@ApiOperation(value = "add child category", notes = "하위 카테고리 등록")
  	@ApiImplicitParams({
  			@ApiImplicitParam(name="vo", value="카테고리", required=true, dataType="CategoryVo", defaultValue=""),
  			@ApiImplicitParam(name="parentCategoryNo", value="상위카테고리번호", required=true, dataType="String", defaultValue=""),
  	})
  	@PutMapping("/{no}")
  	public JSONResult add(@RequestBody @Valid CategoryVo vo, @PathVariable(value = "no") Long parentCategoryNo, BindingResult result){
  		if (result.hasErrors()) {
  			// 에러 메세지 확인
  			List<ObjectError> list = result.getAllErrors();
  			for (ObjectError error : list) {
  				System.out.println("Validation Error : " + error);
  				return JSONResult.fail("invalid Data");
  			}
  		}
  
  		vo.setParentNo(parentCategoryNo);
  		vo = adminCategoryService.addChildCategory(vo);
  
  		return JSONResult.success(vo);
  	}
  
  ```

  - AdminCategoryServiceImpl.java

  ```java
      @Override
      public CategoryVo addChildCategory(CategoryVo vo) {
          return adminCategoryDao.addChildCategory(vo);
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
  	<insert id="insertChild" parameterType="categoryvo">
  		insert into category_child(no, name, category_parent_no) values (nextval('category_child_no_seq') , #{name }, #{parentNo})
  		<selectKey resultType="long" keyProperty="no" order="AFTER">
  			select currval('category_child_no_seq')
  		</selectKey>
  	</insert>
  ```

  

- Appendix.

  - child는 포함되어야 할 parent 카테고리가 있기 때문에, 파라메터로 자신의 정보, 부모의 번호 두개를 받는다.

