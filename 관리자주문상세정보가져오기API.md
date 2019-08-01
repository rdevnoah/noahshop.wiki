- Request

  > - method : GET
  >
  > - Params 
  >
  >   no:Long:PathVariable - 상세 정보를 가져올 주문 번호

- Response

  > - Response Code : 200 : 성공
  >
  >   case. GET 데이터 성공
  >
  > - Response Code: 404 : 실패

- 동작 Code

  - AdminOrderController.java 

  ```java
      @ApiOperation(value = "get detail order by no", notes = "관리자 주문 상세정보")
      @ApiImplicitParams({
              @ApiImplicitParam(name="no", value="상품번호", required=true, dataType="Long", defaultValue="")
      })
      @GetMapping("/detail/{no}")
      public JSONResult getDetailByNo(@PathVariable(value = "no") Long no){
          Map<String, Object> map = adminOrderService.getDetailByNo(no);
  
          return JSONResult.success(map);
      }
  ```

  - AdminOrderServiceImpl.java

  ```java
      @Override
      public Map<String, Object> getDetailByNo(Long no) {
          Map<String, Object> map = new HashMap<>();
  
          // 주문한 상품 상세정보 : order_product, product_detail
          List<OrderProductDetailDto> productDetailDto = adminOrderDao.getDetailByNo(no);
          map.put("productList", productDetailDto);
  
  
          return map;
      }
  ```

  

- TC Code

  AdminOrderControllerTest.java

  ```java
      @Test
      public void testgetDetail() throws Exception{
          ResultActions resultActions = mockMvc.perform(get("/api/admin/order/detail/{no}", 19L).contentType(MediaType.APPLICATION_JSON));
  
          resultActions.andExpect(status().isOk())
                  .andDo(print())
                  .andExpect(jsonPath("$.result", is("success")));
      }
  ```

- Query - Mybatis Mapper

  ```xml
  	<select id="getDetailByNo" parameterType="long" resultType="orderproductdetaildto">
  		select a.order_no as orderNo,
  				a.product_detail_no as productDetailNo,
  				a.quantity as quantity,
  				a.option_child1_no as optionChildNo1,
  				a.option_child2_no as optionChildNo2,
  				(select name from option_child where no=a.option_child1_no) as optionChildName1,
  				(select name from option_child where no=a.option_child2_no) as optionChildName2,
  				a.name as productName
  		from
  			(select op.order_no, op.product_detail_no , op.quantity, pd.option_child1_no, pd.option_child2_no, p.name
  			 from order_product op, product_detail pd, product p, option_child oc
  			 where op.product_detail_no=pd."no"
  				and pd.product_no=p."no"
  				and pd.option_child1_no=oc."no"
  				and op.order_no=#{no }) a
  	</select>
  ```

  

- Appendix.

  - 주문 상세정보를 가져오기 위해 여러 테이이블을 조인한다.

