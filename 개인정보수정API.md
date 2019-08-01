- Request

  > - method : PUT
  > - Params 
  >
  > vo:MemberVo - 사용자가 입력한 정보가 변경된 새로운 개인정보

- Response

  > - Response Code : 200 : 성공
  >
  > case. 데이터 PUT 성공
  >
  > - Response Code: 404 : 실패
  >
  > case. Invalid 데이터

- 동작 Code

  - MemberController.java 

  ```java
  @ApiOperation(value = "modify member info", notes = "회원정보 수정")
  	@ApiImplicitParams({
  			@ApiImplicitParam(name = "vo", value = "수정할 회원정보", required = true, dataType = "MemberVo", defaultValue = "") })
  	@PutMapping("/modify")
  	public ResponseEntity<JSONResult> modify(@RequestBody @Valid MemberVo vo, BindingResult result) {
  		if (result.hasErrors()) {
  			// 에러 메세지 확인
  			List<ObjectError> list = result.getAllErrors();
  			for (ObjectError error : list) {
  				System.out.println("Validation Error : " + error);
  				return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(error.getDefaultMessage()));
  			}
  		}
  
  		memberService.updateMember(vo);
  
  		return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(vo));
  	}
  ```

  - MemberServiceImpl.java

  ```java
      @Override
      public void updateMember(MemberVo vo) {
  		Map<String, Object> map = new HashMap<>();
  		String key = memberDao.getKeyByNo(vo.getNo());
  		map.put("key", key);
  		map.put("vo", vo);
          memberDao.updateMember(map);
      }
  ```

  

- TC Code

  MemberControllerTest.java

  ```java
  	@Rollback(true)
  	@Test
  	public void testModify() throws Exception {
  		MemberVo vo = new MemberVo();
  		vo.setNo(1L);
  		vo.setId("zzagam2");
  		vo.setAddress("미국 플로리다주");
  		vo.setName("김똥개");
  		vo.setPassword("qntlfwkd1!");
  		vo.setEmail("test@test.com");
  		vo.setTel("010-1111-1111");
  
  		ResultActions resultActions = mockMvc.perform(put("/api/user/modify").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
  
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("success")));
  		
  		// invalid
  		vo.setTel(null);
  
  		resultActions = mockMvc.perform(put("/api/user/modify").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
  
  		resultActions.andDo(print())
  					 .andExpect(status().isBadRequest())
  					 .andExpect(jsonPath("$.result", is("fail")));
  		
  	}
  ```

- Query - Mybatis Mapper

  ```xml
  	<update id="updateMember" parameterType="map">
  			update member
  			set password=#{vo.password }
  				, address = encode(encrypt(convert_to(#{vo.address },'utf8'),convert_to(#{key },'utf8'), 'aes'),'hex')
  				, tel = encode(encrypt(convert_to(#{vo.tel },'utf8'),convert_to(#{key},'utf8'), 'aes'), 'hex')
  			where no=#{vo.no }
  	</update>
  ```

  

- Appendix.

  - member_no에 따라 암복호화를 위한 Key값을 가져오고 회원번호와 함께 데이터를 보낸다.
  - 변경하는 일부데이터에 대한 update가 아니라 전부가 변한다.
  - 만일, updqte가 자주 일어난다면, 모든 데이터를 scanning해서 변경하는 것이 아니라 변경할 데이터만 입력받아 처리하는 것이 쿼리의 속도 향상이 도움이 될 것이다.

