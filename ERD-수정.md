### 2019.07.19

![erd_ve02](https://github.com/rdevnoah/noahshop/blob/master/images/erd_ver02.png?raw=true)


#### 내용

1. 카테고리, 옵션 세분화
2. 상품의 옵션 별로 상품 재고 등록 불가능 해결

#### 변경사항

1. Category - category_Child, category_parent 추가
2. option_child : 상품 여러 옵션 조합을 위해 product_Detail에 다중으로 연결
3. PK type serial8 미사용 : db에서 seq 생성후 사용.
_ _ _

### 2019.07.25

![erd_0725](https://github.com/rdevnoah/noahshop/blob/master/images/ERD0725%EC%88%98%EC%A0%95.png?raw=true)

#### 내용

1. display_product 테이블이 존재함으로써, 재고관리가 더욱 복잡해졌다.
2. display_product 테이블의 역할은 product_detail 테이블이 할 수 있다.
3. 재고 관리는 product_detail 테이블의 stock에서 진행하고 트랜잭션 처리한다.

#### 변경사항
1. display_product 테이블 삭제
2. 기존 display_product의 참조는 product_detail이 대신한다.