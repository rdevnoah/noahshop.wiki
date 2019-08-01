- Request

  > - method : GET
  > - Params

- Response

  > - Response Code : 200 : 성공
  >
  > case. 데이터 GET 성공
  >
  > - Response Code: 404 : 실패

- 동작 Code

  - AdminOrderController.java 

  ```java
      @ApiOperation(value = "get order list by admin", notes = "관리자 주문 리스트")
      @GetMapping("/list")
      public JSONResult getOrderList(){
          List<OrderVo> list = adminOrderService.getOrderList();
          return JSONResult.success(list);
      }
  ```

  - AdminOrderServiceImpl.java

  ```java
      @Override
      public List<OrderVo> getOrderList() {
          
          return adminOrderDao.getOrderList();
      }
  ```

  

- TC Code

  AdminMemberControllerTest.java

  ```java
      @Test
      public void testgetList() throws Exception {
          ResultActions resultActions = mockMvc.perform(get("/api/admin/order/list").contentType(MediaType.APPLICATION_JSON));
  
          resultActions.andExpect(status().isOk())
                  .andDo(print())
                  .andExpect(jsonPath("$.result", is("success")));
  
      }
  ```

- Query - Mybatis Mapper

  ```xml
  	<select id="getList" resultType="ordervo">
  		select
  			o.no,
  			o.member_no as memberNo,
  			o.order_code as orderCode,
  			o.order_date as orderDate,
  			o.address,
  			o.is_member as isMember,
  			o.password,
  			o.payment,
  			o.price,
  			o.buyer_name as buyerName,
  			o.email,
  			o.status,
  			o.buyer_tel as buyerTel,
  			d.status as deliveryStatus
  		from "order" o, delivery d
  		where o.no=d.no
  		order by order_date
  	</select>
  ```

  

- Appendix.

  - 지금까지 모든 주문 내역을, 배송여부, 주문처리 여부와 상관없이 가져온다.

