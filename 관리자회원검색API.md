- Request

  > - method : GET
  > - Params 
  >
  > id:String - 검색하기 위한 아이디

- Response

  > - Response Code : 200 : 성공
  >
  > case. 데이터 GET 성공
  >
  > - Response Code: 404 : 실패

- 동작 Code

  - AdminMemberController.java 

  ```java
      @ApiOperation(value = "search member by id", notes = "관리자 회원 아이디 검색")
      @ApiImplicitParams({
              @ApiImplicitParam(name="id", value="회원 아이디", required=true, dataType="String", defaultValue="")
      })
      @GetMapping("/search/{id}")
      public JSONResult searchMemberById(@PathVariable(value = "id") String id){
          List<MemberVo> list = adminMemberService.searchMemberById(id);
  
          return JSONResult.success(list);
  
      }
  ```

  - AdminMemberServiceImpl.java

  ```java
      @Override
      public  List<MemberVo> searchMemberById(String id) {
          
          return adminMemberDao.searchMemberById(id);
      }
  ```

  

- TC Code

  AdminMemberControllerTest.java

  ```java
      @Test
      public void testSearchMemberById() throws Exception{
          ResultActions resultActions = mockMvc.perform(get("/api/admin/user/search/{id}","us").contentType(MediaType.APPLICATION_JSON));
  
          resultActions.andExpect(status().isOk())
                  .andDo(print())
                  .andExpect(jsonPath("$.result", is("success")));
      }
  
  ```

- Query - Mybatis Mapper

  ```xml
  	<select id="searchMemberById" parameterType="string" resultType="membervo">
  		select a.no, a.id, a.name, a.tel, a.address, a.email, a.joinDate, a.role
  		from (select no
  				, convert_from(decrypt(decode(m.id,'hex'), convert_to(k.key, 'utf8'),'aes'),'utf8') as id
  				, convert_from(decrypt(decode(m.name,'hex'), convert_to(k.key, 'utf8'),'aes'),'utf8') as name
  				, convert_from(decrypt(decode(m.tel,'hex'), convert_to(k.key, 'utf8'),'aes'),'utf8') as tel
  				, convert_from(decrypt(decode(m.address,'hex'), convert_to(k.key, 'utf8'),'aes'),'utf8') as address
  				, convert_from(decrypt(decode(m.email,'hex'), convert_to(k.key, 'utf8'),'aes'),'utf8') as email
  				, m.join_date as joinDate
  				, role
  			from member m, key k
  			where m.no=k.member_no ) a
  		where id::text like concat('%', #{id }, '%')
  	</select>
  ```

  

- Appendix.

  - 복호화하기 위해 key 테이블과 조인하여 데이터를 가져온다.
  - 복호화 한 테이블에서 입력한 id로 회원을 검색한 뒤, 회원 정보를 가져온다.

