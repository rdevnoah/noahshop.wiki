- Request

  > - method : GET
  > - Params 
  >   - no:Long:PathVariable - 상세보기 할 상품 번호

- Response

  > - Response Code : 200 : 성공
  >
  > case. 상품 가져오기 
  >
  > - Response Code: 404 : 실패
  >
  > case. Invalid한 데이터 사용

- 동작 Code

  - ProductController.java 

  ```java
  	@ApiOperation(value="get product's detail info", notes = "상품 상세정보 가져오기")
  	@ApiImplicitParams({
  		@ApiImplicitParam(name="no", value="상품번호", required=true, dataType="long", defaultValue="")
  	})
  	@GetMapping("/detail/{no}")
  	public JSONResult getDetail(@PathVariable Long no) {
  
  		//상품상세정보
  		Map<String, Object> map = productService.getProductDetail(no);
  
  		return JSONResult.success(map);
  	}
  ```

  - ProductServiceImpl.java

  ```java
      @Transactional
      @Override
      public Map<String, Object> getProductDetail(Long no) {
          Map<String, Object> map = new HashMap<>();
  
          // product 정보
          // product Detail 정보
          // product image 정보
  
          ProductVo productVo = productDao.getProductByNo(no);
          map.put("productDetail", productVo);
          // option 정보
          List<OptionVo> optionList = optionDao.getOptionListByProductNo(no);
  
          map.put("optionList", optionList);
  
  
          //Todo: getImage in getProductDetail();
          return map;
      }
  ```

- TC Code

  ProductControllerTest.java

  ```java
  	@Test
  	public void testGetDetail() throws Exception {
  
  		// product no에 따라 상품 가져오기 형재 product_no 3
  
  		ResultActions resultActions = mockMvc.perform(get("/api/product/detail/{no}", 1L).contentType(MediaType.APPLICATION_JSON));
  		resultActions.andExpect(status().isOk())
  			 		 .andDo(print());
  	}
  ```

- Query - Mybatis Mapper

  ```xml
  	<select id="getProductByNo" parameterType="long" resultMap="productResult">
  		select p.no,
  			p.category_no as categoryNo,
  			p.code as code,
  			p.price as price,
  			p.description as description,
  			p.dp_main as dpMain,
  			p.name as name,
  			p.is_sell as isSell,
  			i.no as imageNo,
  			i.url as imageUrl
  		from product p, product_image i
  		where p.no=#{no }
  	</select>
  
      <select id="getListByProductNo" parameterType="long" resultType="optionVo">
          select *
          from(
                  select oc.no as no, oc.name as name, oc.option_parent_no as parentNo, op.name as parentName
                  from option_child oc, (select distinct a.option_child1_no
                                         from (select *
                                               from product_detail
                                               where product_no=#{no }) a) b, option_parent op
                  where oc.no=b.option_child1_no and oc.option_parent_no=op.no
                  union
                  select oc.no as no, oc.name as name, oc.option_parent_no as parentNo, op.name as parentName
                  from option_child oc, (select distinct a.option_child2_no
                                         from (select *
                                               from product_detail
                                               where product_no=#{no }) a) b, option_parent op
                  where oc.no=b.option_child2_no and oc.option_parent_no=op.no
          ) c order by c.parentNo, c.no
      </select>
  
  	<resultMap id="productResult" type="productvo">
  		<result property="no" column="no"/>
  		<result property="categoryNo" column="categoryNo"/>
  		<result property="code" column="code"/>
  		<result property="price" column="price"/>
  		<result property="description" column="description"/>
  		<result property="dpMain" column="dpMain"/>
  		<result property="name" column="name"/>
  		<result property="isSell" column="isSell"/>
  		<collection property="imageList" javaType="java.util.ArrayList" ofType="imagevo">
  			<id property="no" column="imageNo"/>
  			<id property="url" column="imageUrl"/>
  		</collection>
  	</resultMap>
  ```

  

- Appendix.

  - 상품 정보 가져오는 getProductByNo(no) 와, 상품의 옵션을 가져오는 getOptionListByProductNo(no) 를 따로 가져와서 보낸다.