- Request

  > - method : Post
  > - Params 
  >   - MemberVo : 회원가입할 사용자의 정보

- Response

  > - Response Code : 200 : 성공
  >
  > case. 회원가입 성공처리
  >
  > - Response Code: 404 : 실패
  >
  > case. Invalid한 데이터 사용

- 동작 Code

  - MemberController.java 

  ```java
  	@ApiOperation(value = "join", notes = "회원가입 처리")
  	@ApiImplicitParams({
  			@ApiImplicitParam(name = "vo", value = "회원정보", required = true, dataType = "MemberVo", defaultValue = "") })
  	@PutMapping
  	public ResponseEntity<JSONResult> join(@RequestBody @Valid MemberVo vo, BindingResult result) {
  		if (result.hasErrors()) {
  			String message = "";
  			// 에러 메세지 확인
  			List<ObjectError> list = result.getAllErrors();
  			for (ObjectError error : list) {
  				if (error instanceof FieldError) {
  					System.out.println(error.getObjectName() + "--- ---" + error.getDefaultMessage());
  					FieldError fieldError = (FieldError) error;
  					message = messageSource.getMessage(fieldError, null);
  				}
  
  			}
  			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(message));
  		}
  
  		// add service (add member + add salt + add key)
  		MemberVo authVo = memberService.joinMember(vo);
  
  		return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(authVo));
  	}
  ```

  - MemberServiceImpl.java

  ```java
  	@Transactional
  	@Override
  	public MemberVo joinMember(MemberVo vo) {
  		// make random key;
  		String key = RandomStringUtils.randomAlphanumeric(16);
  		Map<String, Object> map = new HashMap<String, Object>();
  		map.put("key", key);
  		map.put("member", vo);
  		vo.setKey(key);
  		MemberVo joinUser = memberDao.insert(vo);
  		memberDao.insertKey(map);
  		return joinUser;
  	}
  
  ```

- TC Code

  MemberControllerTest.java

  ```java
  		// insert member (invalid data)
  		MemberVo vo = new MemberVo(null, "", "password1!!", "김영호", "010-4532-3018", "대구시 수성구 시지동",
  							"zzagam2@gmail.com", null, null);
  
  		resultActions = mockMvc.perform(put("/api/user").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
  		
  		resultActions.andExpect(status().isBadRequest())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("fail")));
  
  		// insert member (valid data)
  		vo = new MemberVo(null, "zzagam2", "qntlfwkd1!", "김영호", "112-3412-3313", "경기도 수원시 팔달구 우만동",
  							"zzagam2@gmail.com", null, null);
  
  		resultActions = mockMvc.perform(put("/api/user").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
  		
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("success")))
  					 .andExpect(jsonPath("$.data.name", is("김영호")));
  		
  		
  ```

- Query - Mybatis Mapper

  ```xml
  	<insert id="insert" parameterType="membervo">
     		<![CDATA[
  		insert into member 
  		values(nextval('member_no_seq')
  				, encode(encrypt(convert_to(#{id },'utf8'),convert_to(#{key },'utf8'), 'aes'),'hex')
  				, #{password }
  				, encode(encrypt(convert_to(#{name },'utf8'),convert_to(#{key },'utf8'), 'aes'),'hex')
  				, encode(encrypt(convert_to(#{tel },'utf8'),convert_to(#{key },'utf8'), 'aes'),'hex')
  				, encode(encrypt(convert_to(#{address },'utf8'),convert_to(#{key },'utf8'), 'aes'),'hex')
  				, encode(encrypt(convert_to(#{email },'utf8'),convert_to(#{key },'utf8'), 'aes'),'hex')
  				, now()
  				, 'USER')
  		]]>
  		<selectKey resultType="long" keyProperty="no" order="AFTER">
  			select currval('member_no_seq')
  		</selectKey>
  		
  	</insert>
  
  	<insert id="insertKey" parameterType="map">
  	   	<![CDATA[
  		insert into key(member_no, key)
  		values(#{member.no }, #{key })
  		]]>
  	</insert>
  ```

  

- Appendix.

  - 회원마다 암호화 할 때 사용하는 키를 따로 발급받는 부분을 구현하는데 시간이 많이 소요되었다.
  - Apache의 common-lang의 RandomStringUtils를 사용하여 16자리의 랜덤한 키를 발급받았다.