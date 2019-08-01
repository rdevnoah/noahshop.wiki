- Request

  > - method : GET
  > - Params 
  >
  > no:Long:PathVariable - 회원정보 수정을 위해 기존 정보를 가져오기 위한 회워번호

- Response

  > - Response Code : 200 : 성공
  >
  > case. 데이터 GET 성공
  >
  > - Response Code: 404 : 실패

- 동작 Code

  - MemberController.java 

  ```java
  	@ApiOperation(value = "get modify form", notes = "회원정보수정 폼 가져오기")
  	@GetMapping("/modifyform/{no}")
  	public JSONResult modifyForm(@PathVariable(value = "no") Long no) {
  		MemberVo vo = memberService.getMemberByNo(no);
  
  		return JSONResult.success(vo);
  	}
  ```

  - MemberServiceImpl.java

  ```java
  	@Transactional
  	@Override
  	public MemberVo getMemberByNo(Long no) {
  		String key = memberDao.getKeyByNo(no);
  		Map<String, Object> map = new HashMap<String, Object>();
  
  		map.put("no", no);
  		map.put("key", key);
  		return memberDao.getMemberByNo(map);
  	}
  ```

  

- TC Code

  MemberControllerTest.java

  ```java
  	@Test
  	public void testModifyForm() throws Exception {
  		ResultActions resultActions = mockMvc.perform(get("/api/user/modifyform/{no}", 1L).contentType(MediaType.APPLICATION_JSON));
  
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("success")));
  	}
  ```

- Query - Mybatis Mapper

  ```xml
  	<select id="getMemberByNo" parameterType="map" resultType="membervo">
  
  			select no
  			, convert_from(decrypt(decode(id,'hex'), convert_to(#{key }, 'utf8'),'aes'),'utf8') as id
  			, password
  			, convert_from(decrypt(decode(name,'hex'), convert_to(#{key }, 'utf8'),'aes'),'utf8') as name
  			, convert_from(decrypt(decode(tel,'hex'), convert_to(#{key }, 'utf8'),'aes'),'utf8') as tel
  			, convert_from(decrypt(decode(address,'hex'), convert_to(#{key }, 'utf8'),'aes'),'utf8') as address
  			, convert_from(decrypt(decode(email,'hex'), convert_to(#{key }, 'utf8'),'aes'),'utf8') as email
  			, join_date as joinDate
  			, role
  			from member where no=#{no }
  
  	</select>
  ```

  

- Appendix.

  - member_no에 따라 암복호화를 위한 Key값을 가져오고 회원번호와 함께 데이터를 보낸다.