- Request

  > - method : GET
  > - Params 
  >   - {id}:String:PathVariable : 중복확인할 아이디

- Response

  > - Response Code : 200 : 성공
  >
  > case1. 중복되지 않은 아이디
  >
  > case2. Valid한 아이디
  >
  > - Response Code: 404 : 실패
  >
  > case1. 중복되는 아이디
  >
  > case2. Invalid한 아이디 - 글자수 미만
  >
  > case3. Invalid한 아이디 - 공백
  >
  > case4. Invalid한 아이디 - 글자수 초과

- 동작 Code

  - MemberController.java 

  ```java
  	@ApiOperation(value = "check id", notes = "아이디 중복여부 확인")
  	@ApiImplicitParams({
  			@ApiImplicitParam(name = "id", value = "아이디", required = true, dataType = "string", defaultValue = "") })
  	@GetMapping("/checkId/{id}")
  	public JSONResult checkId(@PathVariable(value = "id") String id) {
  		// Validation
  		if (validId(id) == false) {
  			return JSONResult.fail("아이디는 4자 이상 12자 이하입니다.");
  		}
  
  		// checkId Service
  		Boolean isExist = memberService.checkId(id);
  		if (isExist) {
  			return JSONResult.fail("이미 사용중인 아이디입니다.");
  		}
  		return JSONResult.
  ```

  - MemberServiceImpl.java

  ```java
  	@Override
  	public boolean checkId(String id) {
  		String isModify = memberDao.checkId(id);
  		// 비어있으면 아이디 중복 아닌 것.
  		return isModify != null;
  	}
  ```

- TC Code

  MemberControllerTest.java

  ```java
  		// checkId insert data()
  		MemberVo checkVo = new MemberVo(null, "q77q78", "qntlfwkd1!", "김노아", "010-4444-3333", "천안시 서북구 두정동"
  				, "ehfhfhdehd@naver.com", null, null);
  		
  		
  		ResultActions resultActions = mockMvc.perform(put("/api/user").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(checkVo)));
  
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("success")))
  					 .andExpect(jsonPath("$.data.id", is("q77q78")));
  		
  		
  		// check used Id
  		resultActions = mockMvc.perform(get("/api/user/checkId/{id}", "q77q78").contentType(MediaType.APPLICATION_JSON));
  
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("fail")))
  					 .andExpect(jsonPath("$.message", is("이미 사용중인 아이디입니다.")));
  		
  		// check unused Id
  		resultActions = mockMvc.perform(get("/api/user/checkId/{id}", "unused123").contentType(MediaType.APPLICATION_JSON));
  
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("success")))
  					 .andExpect(jsonPath("$.data", is("unused123")));
  		
  		// checkId Validation (invalid)
  		
  		resultActions = mockMvc.perform(get("/api/user/checkId/{id}", "as").contentType(MediaType.APPLICATION_JSON));
  
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("fail")));
  		 
  		// checkId Validation (invalid)
  		
  		resultActions = mockMvc.perform(get("/api/user/checkId/{id}", " ").contentType(MediaType.APPLICATION_JSON));
  
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("fail")));
  		
  		
  		// checkId Validation (invalid)
  		
  		resultActions = mockMvc.perform(get("/api/user/checkId/{id}", "asdlfhaldjksflahsdlfkadfj").contentType(MediaType.APPLICATION_JSON));
  
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("fail")));
  		
  		
  		// checkId Validation (Valid)
  		
  		resultActions = mockMvc.perform(get("/api/user/checkId/{id}", "ghgh123").contentType(MediaType.APPLICATION_JSON));
  
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("success")))
  					 .andExpect(jsonPath("$.data", is("ghgh123")));
  
  ```

- Query - Mybatis Mapper

  ```xml
  	<select id="checkId" parameterType="string" resultType="string">
  		<![CDATA[
  		select id 
  		from (select convert_from(decrypt(decode(m.id,'hex'), convert_to(k.key, 'utf8'),'aes'),'utf8') as id 
  				from member m, key k 
  				where m.no = k.member_no) a
  		where id=#{id }
  		]]>
  	</select>
  ```

  

- Appendix.

  - 중복검사할 때, DB에서 아이디를 복호화한 뒤, 비교한다.