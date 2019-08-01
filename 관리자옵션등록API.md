- Request

  > - method : PUT
  > - Params 
  >   - OptionVo : 등록할 옵션 정보

- Response

  > - Response Code : 200 : 성공
  >
  > case1. 상위옵션 등록
  >
  > case1. 하위옵션 등록
  >
  > - Response Code: 404 : 실패
  >
  > case. Invalid 데이터

- 동작 Code

  - AdminOptionController.java 

  ```java
  @ApiOperation(value = "add parent option", notes = "상위 옵션 등록")
  	@ApiImplicitParams({
  		@ApiImplicitParam(name="vo", value="옵션", required=true, dataType="OptionVo", defaultValue="")
  	})
  	@PutMapping
  	public JSONResult add(@RequestBody @Valid OptionVo vo, BindingResult result) {
  		if (result.hasErrors()) {
  			// 에러 메세지 확인
  			List<ObjectError> list = result.getAllErrors();
  			for (ObjectError error : list) {
  				System.out.println("Validation Error : " + error);
  				return JSONResult.fail("invalid Data");
  			}
  		}
  
  		OptionVo addResult = adminOptionService.addParentOption(vo);
  
  		return JSONResult.success(addResult);
  	}
  
  	@ApiOperation(value = "add child option", notes = "하위 옵션 등록")
  	@ApiImplicitParams({
  			@ApiImplicitParam(name="vo", value="옵션", required=true, dataType="OptionVo", defaultValue=""),
  			@ApiImplicitParam(name="no", value="상위옵션 번호", required=true, dataType="long", defaultValue="")
  	})
  	@PutMapping("/{no}")
  	public JSONResult add(@RequestBody @Valid OptionVo vo, @PathVariable(value = "no") Long parentNo, BindingResult result){
  		if (result.hasErrors()) {
  			// 에러 메세지 확인
  			List<ObjectError> list = result.getAllErrors();
  			for (ObjectError error : list) {
  				System.out.println("Validation Error : " + error);
  				return JSONResult.fail(error.getDefaultMessage());
  			}
  		}
  		vo.setParentNo(parentNo);
  		OptionVo addResult = adminOptionService.addChildOption(vo);
  
  		return JSONResult.success(parentNo);
  	}
  	
  ```

  - AdminOptionServiceImpl.java

  ```java
      @Override
      public OptionVo addChildOption(OptionVo vo) {
          return  adminOptionDao.addChildOption(vo);
      }
  
      @Override
      public OptionVo addParentOption(OptionVo vo) {
          return adminOptionDao.addParentOption(vo);
      }
  
  ```

- TC Code

  MemberControllerTest.java

  ```java
  	@Rollback(true)
  	@Test
  	public void testAdd() throws Exception {
  
  		OptionVo vo = new OptionVo();
  		// 상위옵션 add test
  			vo.setName("COLOR");
  		ResultActions resultActions = mockMvc.perform(put("/api/admin/option").contentType(MediaType.APPLICATION_JSON)
  																							.content(new Gson().toJson(vo)));
  		resultActions.andExpect(status().isOk())
  				  	 .andDo(print())
  				 	 .andExpect(jsonPath("$.data.name", is(vo.getName())));
  
  		// test Validation
  		vo.setName(null);
  		resultActions = mockMvc.perform(put("/api/admin/option").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
  
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("fail")));
  
  
  		// 하위옵션 (테스트시 parentNo 잘 넣어서 테스트하기.(자동화 방법 찾자))
  		// 하위옵션 add test
  		vo.setName("XXS");
  
  		resultActions = mockMvc.perform(put("/api/admin/option/{no}", 1).contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
  
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.data", is(1)));
  	}
  ```

- Query - Mybatis Mapper

  ```xml
      <insert id="insertParent" parameterType="optionvo">
  		insert into option_parent values (nextval('option_parent_no_seq') , #{name })
          <selectKey resultType="long" keyProperty="no" order="AFTER">
              select currval('option_parent_no_seq')
          </selectKey>
  
      </insert>
  
      <insert id="insertChild" parameterType="optionvo">
          insert into option_child(no, name, option_parent_no) values (nextval('option_child_no_seq') , #{name }, #{parentNo})
          <selectKey resultType="long" keyProperty="no" order="AFTER">
              select currval('option_child_no_seq')
          </selectKey>
      </insert>
  ```

  

- Appendix.

  - OptionVo는 child와 parent 정보를 함께 담을 수 있는 dto이다.