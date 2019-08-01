- Request

  > - method : POST
  >
  > - Params 
  >
  >   id:String - 로그인할 아이디
  >
  >   password:String - 로그인할 비밀번호

- Response

  > - Response Code : 200 : 성공
  >
  >   case1. Valid 데이터
  >
  >   case2. Valid 데이터 and 존재하지 않는 사용자
  >
  > - Response Code: 404 : 실패
  >
  >   case. Invalid 데이터

- 동작 Code

  - MemberController.java 

  ```java
  	@ApiOperation(value = "login", notes = "로그인 처리하기")
  	@ApiImplicitParams({
  			@ApiImplicitParam(name = "id", value = "아이디", required = true, dataType = "string", defaultValue = ""),
  			@ApiImplicitParam(name = "password", value = "패스워드", required = true, dataType = "string", defaultValue = "") })
  	@PostMapping("/login")
  	public ResponseEntity<JSONResult> login(@RequestBody MemberVo vo, HttpServletRequest request) {
  
  		// validation
  		Validator validator = Validation.buildDefaultValidatorFactory().getValidator();
  		Set<ConstraintViolation<MemberVo>> validatorResults = validator.validateProperty(vo, "password");
  
  		if (validatorResults.isEmpty() == false) {
  			for (ConstraintViolation<MemberVo> validatorResult : validatorResults) {
  				String message = validatorResult.getMessage();
  
  				// String message = messageSource.getMessage("", null,
  				// LocaleContextHolder.getLocale());
  
  				return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(message));
  			}
  		}
  
  		Map<String, Object> result = new HashMap<>();
  		MemberVo resultVo = memberService.getMemberByIdAndPassword(vo);
  		if (resultVo == null){
  			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("아이디 혹은 비밀번호를 다시 입력하세요"));
  		}
  		result.put("authVo", resultVo);
  		String cartString = cartService.fetchCartByNo(resultVo.getNo());
  		result.put("cart", cartString);
  
  		return ResponseEntity.ok().body(JSONResult.success(result));
  	}
  ```

  - MemberServiceImpl.java

  ```java
      @Override
      public MemberVo getMemberByIdAndPassword(MemberVo vo) {
  		return memberDao.getMemberByIdAndPassword(vo);
      }
  ```

  - CartServiceImpl.java

  ```java
      @Override
      public String fetchCartByNo(Long no) {
          Optional<CartVo> cartInfo = cartRepository.findById(no.toString());
          String info = cartInfo.orElse(new CartVo()).getProductInfo();
  
          return info;
  
      }
  ```

  

- TC Code

  CartControllerTest.java

  ```java
  	@Test
  	public void testLogin() throws Exception {
  
  		// valid data test
  		String id = "user2";
  		String password = "qlalfqjsgh1!";
  		// 임시로 tel을 null validator 추가해준 test
  		
  		MemberVo vo = new MemberVo();
  		vo.setId(id);
  		vo.setPassword(password);
  		
  		ResultActions resultActions = mockMvc.perform(post("/api/user/login").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
  
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("success")));
  
  		// valid but not exist user test
  		id = "hoho";
  		password = "qlalfqjsgh4!";
  		vo = new MemberVo();
  		vo.setId(id);
  		vo.setPassword(password);
  
  		resultActions = mockMvc.perform(post("/api/user/login").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
  
  		resultActions.andExpect(status().isBadRequest())
  				.andDo(print())
  				.andExpect(jsonPath("$.result", is("fail")));
  
  		// invalid data test
  		
  		
  		vo.setId("zzagam2");
  		vo.setPassword("qlalfqjsgh1");
  
  		resultActions = mockMvc.perform(post("/api/user/login").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
  
  		resultActions.andExpect(status().isBadRequest())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("fail")));
  
  
  	}
  ```

- Query - Mybatis Mapper

  ```xml
  	<select id="getMemberByIdAndPassword" parameterType="membervo" resultType="membervo">
  		select m.no,
  			   convert_from(decrypt(decode(m.id,'hex'), convert_to(k.key, 'utf8'),'aes'),'utf8') as id,
  			   convert_from(decrypt(decode(name,'hex'), convert_to(k.key, 'utf8'),'aes'),'utf8') as name,
  			   convert_from(decrypt(decode(tel,'hex'), convert_to(k.key, 'utf8'),'aes'),'utf8') as tel,
  			   convert_from(decrypt(decode(address,'hex'), convert_to(k.key, 'utf8'),'aes'),'utf8') as address,
  			   convert_from(decrypt(decode(email,'hex'), convert_to(k.key, 'utf8'),'aes'),'utf8') as email,
  			   join_date as joinDate,
  			   role
  		from member m,
  			 (select encode(encrypt(convert_to(#{id },'utf8'),convert_to(a.key,'utf8'), 'aes'),'hex') as id from (select key from key) a) b,
  			 key k
  		where m.id=b.id and k.member_no=m.no and m."password"=#{password }
  	</select>
  ```

  

- Appendix.

  - 회원은 로그인한다.
    - 회원의 경우 로그인하면, Redis에서 장바구니 정보글 가져와 다시 Session에 Fetch 해야한다.