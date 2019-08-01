- Request

  > - method : PUT
  > - Params 
  >   - ProductAddDto : 상품 등록하기 위한 정보를 담은 dto

- Response

  > - Response Code : 200 : 성공
  >
  > case1. 판매여부 N, 메인진열 N, 옵션없는 단일상품
  >
  > case2. 판매여부 Y, 메인진열 N, 옵션 존재하는 상품
  >
  > - Response Code: 404 : 실패
  >
  > case. 잘못된 데이터 입력

- 동작 Code

  - AdminProductController.java 

  ```java
  	@ApiOperation(value = "add product by admin", notes = "관리자 상품 등록")
  	@ApiImplicitParams({
  		@ApiImplicitParam(name="vo", value="상품정보", required=true, dataType="ProductVo", defaultValue="")
  	})
  	@PutMapping
  	public ResponseEntity<JSONResult> add(@RequestBody @Valid ProductAddDto dto, BindingResult result) {
  		
  		//validation
  		if (result.hasErrors()) {
  			// 에러 메세지 확인
  			List<ObjectError> list = result.getAllErrors();
  			for (ObjectError error : list) {
  				System.out.println("Validation Error : " + error);
  				return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("invalid data"));
  			}
  		}
  
  		//Todo: Validation 체크
  
  		//받은 상품정보 저장하기
  		if (dto.getNoOptionStock() != null){
  			adminProductService.addProductNoOption(dto);
  
  		}else{
  			adminProductService.addProduct(dto);
  		}
      
  		return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(dto));
  	}
  ```

  - AdminProductServiceImpl.java

  ```java
      @Transactional
  		@Override
      public boolean addProductNoOption(ProductAddDto dto) {
  
          // 기본 상품정보 add data set
          ProductVo vo = new ProductVo();
          vo.setName(dto.getName());
          vo.setPrice(dto.getPrice());
          vo.setDescription(dto.getDescription());
          vo.setCategoryNo(dto.getCategoryNo());
          vo.setIsSell(dto.getIsSell());
          vo.setDpMain(dto.getDpMain());
          vo.setCode(codeGenerator(dto));
  
          Long productNo = adminProductDao.addProduct(vo);
  
          List<ProductImageVo> images = dto.getImage();
          Map<String, Object> map = new HashMap<String, Object>();
          map.put("no", productNo);
          map.put("images", images);
          // 기본 상품 이미지 등록
          boolean result = adminProductDao.addImage(map);
  
          List<ProductDetailVo> details = new ArrayList<>();
          details.add(new ProductDetailVo(null, dto.getNoOptionStock(), -1L, -1L, productNo));
          adminProductDao.addProductDetail(details);
         
          return result;
      }
  
  		@Transactional
      @Override
      public boolean addProduct(ProductAddDto dto) {
          // 기본 상품정보 add data set
          ProductVo vo = new ProductVo();
          vo.setName(dto.getName());
          vo.setPrice(dto.getPrice());
          vo.setDescription(dto.getDescription());
          vo.setCategoryNo(dto.getCategoryNo());
          vo.setIsSell(dto.getIsSell());
          vo.setDpMain(dto.getDpMain());
          vo.setCode(codeGenerator(dto));
  
          // add product
          Long productNo = adminProductDao.addProduct(vo);
  
          List<ProductImageVo> images = dto.getImage();
          Map<String, Object> map = new HashMap<String, Object>();
          map.put("no", productNo);
          map.put("images", images);
  
          // 기본 상품 이미지 등록
          boolean result = adminProductDao.addImage(map);
  
          List<ProductDetailVo> details = new ArrayList<ProductDetailVo>();
          for (OptionStockVo option : dto.getOptionStockVoList()){
              details.add(new ProductDetailVo(null, option.getStock(), option.getOptionChild1No(), option.getOptionChild2No(), productNo));
          }
  
          adminProductDao.addProductDetail(details);
          
          return result;
      }
  ```

- TC Code

  AdminProductControllerTest.java

  ```java
  	@Test
  	@Rollback(true)
  	public void testAdd() throws Exception {
  
  		ProductAddDto dto = new ProductAddDto();
  		dto.setName("Sample T-shirts");
  
  		dto.setDescription("sample Product Description");
  
  		List<ProductImageVo> images = new ArrayList<ProductImageVo>();
  		ProductImageVo image = new ProductImageVo();
  		image.setUrl("url1");
  		images.add(image);
  
  		image = new ProductImageVo();
  		image.setUrl("url2");
  		images.add(image);
  
  		dto.setImage(images);
  
  		dto.setCategoryNo(1L);
  		dto.setIsSell("N");
  		dto.setDpMain("N");
  
  		// 판매여부 N, 메인DP N, OPTION 없음 // 따라서 dto에 instance V stock 값이 존재
  		dto.setNoOptionStock(120);
  
  		ResultActions resultActions = mockMvc.perform(put("/api/admin/product").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(dto)));
  
  		resultActions.andExpect(status().isOk())
  					 .andDo(print());
  
  		// 판매여부 Y, OPTION 있음
  		dto.setNoOptionStock(null);
  		dto.setIsSell("Y");
  		List<OptionStockVo> optionList = new ArrayList<OptionStockVo>();
  		OptionStockVo option = new OptionStockVo();
  		option.setOptionChild1No(1L);
  		option.setOptionChild1No(4L);
  		option.setStock(230);
  		optionList.add(option);
  		option = new OptionStockVo();
  		option.setOptionChild1No(2L);
  		option.setOptionChild2No(4L);
  		option.setStock(120);
  		optionList.add(option);
  
  		dto.setOptionStockVoList(optionList);
  		resultActions = mockMvc.perform(put("/api/admin/product").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(dto)));
  		resultActions.andExpect(status().isOk());
  	}
  ```

- Query - Mybatis Mapper

  ```xml
  	<insert id="insertProduct" parameterType="productVo">
  		insert into product(no, category_no, code, name, price, description, reg_date, dp_main, is_sell)
  		values( nextval('product_no_seq'), #{categoryNo }, #{code }, #{name }, #{price }, #{description }, now(), #{dpMain }::dp_main, #{isSell }::is_sell)
  		<selectKey resultType="long" keyProperty="no" order="AFTER">
  			select currval('product_no_seq')
  		</selectKey>
  	</insert>
  
  	<insert id="insertImage" parameterType="map">
  		insert into product_image
  		values
  		<foreach collection="images" item="item" index="index" separator=",">
  			(nextval('product_image_no_seq'), #{no}, #{item.url})
  		</foreach>
  	</insert>
  	
  		<insert id="insertProductDetail" parameterType="map">
  		insert into product_detail
  		values
  		<foreach collection="list" item="item" index="index" separator=",">
  			(nextval('product_detail_no_seq'), #{item.stock}, #{item.optionChildNo1}, #{item.optionChildNo2} ,#{item.productNo})
  		</foreach>
  
  	</insert>
  ```

  

- Appendix.

  - service의 add메소드에는 여러 dao 메소드가 불린다. 따라서 `@Transactional` 을 통해 트랜잭션 처리가 이루어지도록 한다. isolation level은 1차에서는 기본으로 설정하였다.

  - ProductAddDto에는 Product정보, ProductDetail정보, Option정보, ProductImage 정보를 포함한다.

  - ProductAddDto.java

    ```java
    package com.cafe24.noahshop.dto;
    
    import com.cafe24.noahshop.vo.OptionStockVo;
    import com.cafe24.noahshop.vo.ProductImageVo;
    
    import java.util.List;
    
    public class ProductAddDto {
    
        private String no;
        private String name;
        private int price;
        private String description; //html 문서 내용
    
        private List<ProductImageVo> image;
    
        private String dpMain;
        private String isSell;
    
        private Long categoryNo;
    
        private Integer noOptionStock;
        
        private List<OptionStockVo> optionStockVoList;
    
        public ProductAddDto() {
        }
      
        public ProductAddDto(String no, String name, int price, String description, List<ProductImageVo> image, String dpMain, String isSell, Long categoryNo, Integer noOptionStock, List<OptionStockVo> optionStockVoList) {
            this.no = no;
            this.name = name;
            this.price = price;
            this.description = description;
            this.image = image;
            this.dpMain = dpMain;
            this.isSell = isSell;
            this.categoryNo = categoryNo;
            this.noOptionStock = noOptionStock;
            this.optionStockVoList = optionStockVoList;
        }
    
        public String getNo() {
            return no;
        }
    
        public void setNo(String no) {
            this.no = no;
        }
    
        public String getName() {
            return name;
        }
    
        public void setName(String name) {
            this.name = name;
        }
    
        public int getPrice() {
            return price;
        }
    
        public void setPrice(int price) {
            this.price = price;
        }
    
        public String getDescription() {
            return description;
        }
    
        public void setDescription(String description) {
            this.description = description;
        }
    
        public List<ProductImageVo> getImage() {
            return image;
        }
    
        public void setImage(List<ProductImageVo> image) {
            this.image = image;
        }
    
        public String getDpMain() {
            return dpMain;
        }
    
        public void setDpMain(String dpMain) {
            this.dpMain = dpMain;
        }
    
        public String getIsSell() {
            return isSell;
        }
    
        public void setIsSell(String isSell) {
            this.isSell = isSell;
        }
    
        public Long getCategoryNo() {
            return categoryNo;
        }
    
        public void setCategoryNo(Long categoryNo) {
            this.categoryNo = categoryNo;
        }
    
        public Integer getNoOptionStock() {
            return noOptionStock;
        }
    
        public void setNoOptionStock(Integer noOptionStock) {
            this.noOptionStock = noOptionStock;
        }
    
        public List<OptionStockVo> getOptionStockVoList() {
            return optionStockVoList;
        }
    
        public void setOptionStockVoList(List<OptionStockVo> optionStockVoList) {
            this.optionStockVoList = optionStockVoList;
        }
    }
    
    ```

    