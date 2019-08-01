- Request

  > - method : GET
  > - Params 

- Response

  > - Response Code : 200 : 성공
  >
  >   case. GET 성공
  >
  > - Response Code: 404 : 실패

- 동작 Code

  - AdminCategoryController.java 

  ```java
  	@ApiOperation(value="get Category List", notes = "카테고리 리스트 가져오기")
  	@GetMapping
  	public JSONResult getList() {
  		List<CategoryVo> list = adminCategoryService.getList();
  
  		return JSONResult.success(list);
  	}
  ```

  - AdminCategoryServiceImpl.java

  ```java
      @Override
      public List<CategoryVo> getList() {
  
          return adminCategoryDao.getList();
      }
  ```

  

- TC Code

  AdminCategoryControllerTest.java

  ```java
  	@Test
  	public void testGetList() throws Exception{
  
  		ResultActions resultActions = mockMvc.perform(get("/api/admin/category").contentType(MediaType.APPLICATION_JSON));
  		resultActions.andExpect(status().isOk())
  				.andDo(print())
  				.andExpect(jsonPath("$.result", is("success")));
  	}
  
  ```

- Query - Mybatis Mapper

  ```xml
  	<resultMap id="categoryResult" type="categoryvo">
  		<result property="no" column="no"/>
  		<result property="name" column="name"/>
  		<collection property="childList" javaType="java.util.ArrayList" ofType="categoryvo">
  			<id property="no" column="child_no"/>
  			<id property="name" column="child_name"/>
  		</collection>
  	</resultMap>
  ```

  

- Appendix.

  - 카테고리 정보는 child와 parent 모두 가져와야 한다.

