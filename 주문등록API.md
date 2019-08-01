- Request

  > - method : PUT
  > - Params 
  >   - vo:OrderVo - 주문 등록 시 사용자가 입력한 주문정보

- Response

  > - Response Code : 200 : 성공
  >
  >   case1. 회원 주문처리
  >
  >   case2. 비회원 주문처리
  >
  >   case2. 재고 초과 주문처리. 200성공이지만, result로 StockException의 메세지를 가져온다.
  >
  > - Response Code: 404 : 실패
  >
  >   case. Invalid한 데이터 사용

- 동작 Code

  - OrderController.java 

  ```java
  	@ApiOperation(value="add order", notes = "상품 주문처리")
  	@ApiImplicitParams({
  		@ApiImplicitParam(name="vo", value="주문처리할 정보", required=true, dataType="OrderVo", defaultValue="")
  	})
  	@PutMapping
  	public JSONResult addOrder(@Valid @RequestBody OrderVo vo, BindingResult result) {
  		
  		//validation
  		if (result.hasErrors()) {
  			// 에러 메세지 확인
  			List<ObjectError> list = result.getAllErrors();
  			for (ObjectError error : list) {
  				System.out.println("Validation Error : " + error);
  				return JSONResult.fail("invalid data");
  			}
  		}
  
  		//재고 서비스를 통해 재고 있는지 확인 없으면 error message 리턴
  		try{
  			stockService.checkStock(vo);
  		}catch(StockException e){
  			return JSONResult.fail(e.getMessage());
  		}
  		
  		vo = orderService.addOrder(vo);
  		
  		return JSONResult.success(vo);
  	}
  ```

  - StockServiceImp.java

  ```java
      @Override
      public void checkStock(OrderVo vo) throws StockException {
          int stock = stockDao.checkStock(vo);
          if (stock < 0){
              throw new StockException("재고가 부족합니다.");
          }
      }
  ```

  - OrderServiceImpl.java

  ```java
      @Transactional
      @Override
      public OrderVo addOrder(OrderVo vo) {
  
          // 재고 확인을 통해 재고에서 구매량 뺀 값이 0보다 작으면 return error. (throw transaction?)
  
          //todo: code Generate
  
          vo.setOrderCode(orderCodeGenerator(vo.getBuyerTel()));
          //1. order 테이블 insert
          vo = orderDao.addOrder(vo);
  
          //2. order_product 테이블 insert
          vo = orderDao.addOrderProduct(vo);
  
          //3. delivery 테이블 insert
          DeliveryVo deliveryVo = new DeliveryVo();
          deliveryVo.setNo(vo.getNo());
          deliveryVo.setName(vo.getBuyerName());
          deliveryVo.setAddress(vo.getAddress());
          deliveryVo.setMessage(vo.getMessage());
          deliveryVo.setStatus("배송준비중");
          deliveryVo.setTel(vo.getBuyerTel());
  
          deliveryVo = orderDao.addDelivery(deliveryVo);
  
          stockDao.updateStock(vo);
  
          return vo;
      }
  
  
      @Override
      public String orderCodeGenerator(String tel) {
          String result = "GeneratedCode";
          return result;
      }
  ```

  

- TC Code

  OrderControllerTest.java

  ```java
  	@Rollback(true)
  	@Test
  	public void testAddOrder() throws Exception {
  
  		// 주문 처리
  
  		// 회원 - no:null, member_no:1L, order_no:null, order_date:null, address:대구 광역시 수성구 시지동 청구전원아파트 102동 701호, isMember='T', password:null, payment:카드결제,
  		// buyerName:null, email:zzagam2@gmail.com, status: 결제대기, buyerTel: 010-4532-3018
  		// order_Product - order_no=null, poduct_detail_no=1, quantity:3
  
  		OrderVo vo = new OrderVo();
  
  		vo.setMemberNo(1L);
  		vo.setBuyerName("김영호");
  		vo.setAddress("대구 광역시 수성구 시지동 청구전원아파트 102동 701호");
  		vo.setIsMember("Y");
  		vo.setPayment("카드결제");
  		vo.setEmail("zzagam2@gmail.com");
  		vo.setStatus("결제대기");
  		vo.setBuyerTel("010-4532-3018");
  		vo.setPrice(23000);
  		vo.setProductDetailNo(4L);
  		vo.setQuantity(3);
  		vo.setMessage("부재시 경비실에 맡겨주세요");
  
  		ResultActions resultActions = mockMvc.perform(put("/api/order").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
  
  		resultActions.andExpect(status().isOk())
  					 .andDo(print());
  
  		//test 재고 초과 주문
  		vo.setQuantity(120);
  
  		resultActions = mockMvc.perform(put("/api/order").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
  
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("fail")));
  
  
  		// 비회원 - no:null, member_no:null, order_no:null, order_date:null, address:대구 광역시 수성구 시지동 청구전원아파트 102동 701호, isMember='N', password:"qlalfqjsgh2@", payment:카드결제,
  		// buyerName:김자감, email:zzagam2@gmail.com, status: 결제대기, buyerTel: 010-1111-1111
  		// order_Product - order_no=null, poduct_detail_no=1, quantity:3
  
  		vo = new OrderVo();
  		vo.setBuyerName("김자감");
  		vo.setAddress("대구 광역시 수성구 시지동 청구전원아파트 102동 701호");
  		vo.setIsMember("N");
  		vo.setPayment("무통장입금");
  		vo.setEmail("zzagam2@gmail.com");
  		vo.setStatus("결제대기");
  		vo.setBuyerTel("010-4532-3018");
  		vo.setPrice(23000);
  		vo.setProductDetailNo(4L);
  		vo.setQuantity(3);
  		vo.setPassword("qlalfqjsgh2@");
  		vo.setMessage("문앞에 놔둬주세요");
  
  		resultActions = mockMvc.perform(put("/api/order").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
  
  		resultActions.andExpect(status().isOk())
  					 .andDo(print());
  
  		
  		vo.setIsMember(null);
  
  		resultActions = mockMvc.perform(put("/api/order").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
  
  		resultActions.andExpect(status().isOk())
  					 .andDo(print())
  					 .andExpect(jsonPath("$.result", is("fail")));
  	}
  ```

- Query - Mybatis Mapper

  ```xml
  	<insert id="insertOrder" parameterType="ordervo">
  		insert into "order"(no, member_no, order_code,
  							order_date, address, is_member,
  							password, payment, price,
  							buyer_name, email, status, buyer_tel)
  		values (nextval('order_no_seq'), #{memberNo}, #{orderCode },
  							now(), #{address }, #{isMember }::is_member,
  							#{password }, #{payment }::order_payment, #{price },
  							#{buyerName }, #{email }, #{status }::order_status, #{buyerTel})
  
  		<selectKey resultType="long" keyProperty="no" order="AFTER">
  			select currval('order_no_seq')
  		</selectKey>
  	</insert>
  
  	<insert id="insertOrderProduct" parameterType="ordervo">
  		insert into order_product(order_no, product_detail_no, quantity)
  		values (#{no }, #{productDetailNo }, #{quantity })
  	</insert>
  
  	<insert id="insertDelivery" parameterType="deliveryvo">
  		insert into delivery(no, status, name, address, tel, message)
  		values(#{no }, #{status }::delivery_status, #{name }, #{address }, #{tel }, #{message })
  
  	</insert>
  
  	<select id="checkStockFromOrder" parameterType="ordervo" resultType="int">
  		select (stock - #{quantity })
  		from product_detail
  		where no=#{productDetailNo }
  	</select>
  
  	<update id="updateStockFromOrder" parameterType="ordervo">
  		update product_detail set stock=stock-#{quantity }
  		where no=#{productDetailNo }
  	</update>
  
  ```

  

- Appendix.

  - 상품의 재고를 파악하는 StockService가 추가되었다.
  - 재고보다 많은 수량은 주문하면 StockException을 던져준다.
  - 회원이든 비회원이든 같은 주문 api를 활용한다. 다만, OrderVo에 포함되는 내용은 다르고, 차이에 대한 주문처리는 DB의 쿼리에서 적절히 입력된다.
  - 또한, 주문처리 이후에 바로 기존 상품의 재고를 변경하게 한다.