테스트하기 위해 Linux가 아닌, Local 환경의 DB Server를 두어, 언제든지 마음껏 추가, 삭제할 수 있도록 하였다. 

- Local 구성

  - DBMS : PostgreSQL
  - OS : MacOS
  - username : mall
  - data cluster(database) name : mall

- 테이블의 DDL은 EXERD의 포워드 엔지니어링 기능을 활용하였으며, serial8 타입은 사용하지 않고, 테이블 생성 후 필요한 시퀀스는 직접 생성하였다.

- 테이블의 enum 타입은 직접 type을 생성하였다.

- get List를 테스트하기 위해 코드 상에서 insert를 중복하지 않고, get List 테스트에서는 제대로 get 해오는지만 테스트하기 위해 임시 데이터들을 넣어두었다. 

- DB 모델링이 미숙해, 구현하는 중에 DB테이블 구조를 수정하는 일이 두번 있었다. 모두 긴 시간이 소요되었으며, 지금도 전혀 완벽하진 않지만 필수 기능은 어찌어찌 구현되고 있다. 서비스의 전체 비즈니스 로직에 적당한 모델링을 효과적으로 완료할 수 있는 노하우를 길러야 한다.

- 아래는 테스트용 DB에 저장할 데이터 쿼리들이다.

  ```sql
  -- before create, set DB clean
  drop type dp_main;
  drop type member_role;
  drop type is_sell;
  drop type is_member;
  drop type order_payment;
  drop type order_status;
  drop type delivery_status;
  
  -- product enum 'dp_main'
  create type dp_main as enum('Y', 'N');
  
  -- member enum 'member_role'
  create type member_role as enum('USER','ADMIN');
  
  -- product enum 'is_sell'
  create type is_sell as enum('Y','N');
  
  -- order enum 'is_member'
  create type is_member as enum('Y','N');
  
  -- order enum 'order_payment'
  create type order_payment as enum('무통장입금','카드결제');
  
  -- order enum 'order_status'
  create type order_status as enum('결제대기', '결제완료');
  
  -- delivery enum 'delivery_status'
  create type delivery_status as enum('배송준비중', '배송중', '배송완료');
  
  -----------drop sequence
  drop sequence member_no_seq;
  drop sequence order_no_seq;
  drop sequence category_parent_no_seq;
  drop sequence category_child_no_seq;
  drop sequence product_image_no_seq;
  drop sequence product_no_seq;
  drop sequence product_detail_no_seq;
  drop sequence option_child_no_seq;
  drop sequence option_parent_no_seq;
  
  
  -----------create sequence
  create sequence member_no_seq start 1;
  create sequence order_no_seq start 1;
  create sequence category_parent_no_seq start 1;
  create sequence category_child_no_seq start 1;
  create sequence product_image_no_seq start 1;
  create sequence product_no_seq start 1;
  create sequence product_detail_no_seq start 1;
  create sequence option_child_no_seq start 1;
  create sequence option_parent_no_seq start 1;
  
  -- test member insert
  insert into member 
  		values(nextval('member_no_seq')
  				, encode(encrypt(convert_to('user1','utf8'),convert_to('abcdefghijklmnop','utf8'), 'aes'),'hex')
  				, 'qlalfqjsgh1!'
  				, encode(encrypt(convert_to('김영호','utf8'),convert_to('abcdefghijklmnop','utf8'), 'aes'),'hex')
  				, encode(encrypt(convert_to('010-4532-3018','utf8'),convert_to('abcdefghijklmnop','utf8'), 'aes'),'hex')
  				, encode(encrypt(convert_to('대전충남','utf8'),convert_to('abcdefghijklmnop','utf8'), 'aes'),'hex')
  				, encode(encrypt(convert_to('q77q72@naver.com','utf8'),convert_to('abcdefghijklmnop','utf8'), 'aes'),'hex')
  				, now()
  				, 'USER');
  insert into member 
  		values(nextval('member_no_seq')
  				, encode(encrypt(convert_to('user2','utf8'),convert_to('aaaaaaaaaaaaaaaa','utf8'), 'aes'),'hex')
  				, 'qlalfqjsgh1!'
  				, encode(encrypt(convert_to('김자감','utf8'),convert_to('aaaaaaaaaaaaaaaa','utf8'), 'aes'),'hex')
  				, encode(encrypt(convert_to('010-2222-2222','utf8'),convert_to('aaaaaaaaaaaaaaaa','utf8'), 'aes'),'hex')
  				, encode(encrypt(convert_to('대구시 수성구 시지동','utf8'),convert_to('aaaaaaaaaaaaaaaa','utf8'), 'aes'),'hex')
  				, encode(encrypt(convert_to('zzagam2@gmail.com','utf8'),convert_to('aaaaaaaaaaaaaaaa','utf8'), 'aes'),'hex')
  				, now()
  				, 'USER');
  insert into member 
  		values(nextval('member_no_seq')
  				, encode(encrypt(convert_to('user3','utf8'),convert_to('bbbbbbbbbbbbbbbb','utf8'), 'aes'),'hex')
  				, 'qlalfqjsgh1!'
  				, encode(encrypt(convert_to('김노아','utf8'),convert_to('bbbbbbbbbbbbbbbb','utf8'), 'aes'),'hex')
  				, encode(encrypt(convert_to('010-3333-3333','utf8'),convert_to('bbbbbbbbbbbbbbbb','utf8'), 'aes'),'hex')
  				, encode(encrypt(convert_to('수원시 팔달구 우만동','utf8'),convert_to('bbbbbbbbbbbbbbbb','utf8'), 'aes'),'hex')
  				, encode(encrypt(convert_to('rdevnoah@icloud.com','utf8'),convert_to('bbbbbbbbbbbbbbbb','utf8'), 'aes'),'hex')
  				, now()
  				, 'USER');
  
  insert into member 
  		values(nextval('member_no_seq')
  				, encode(encrypt(convert_to('admin','utf8'),convert_to('cccccccccccccccc','utf8'), 'aes'),'hex')
  				, 'qlalfqjsgh1!'
  				, encode(encrypt(convert_to('김노아','utf8'),convert_to('cccccccccccccccc','utf8'), 'aes'),'hex')
  				, encode(encrypt(convert_to('010-3333-3333','utf8'),convert_to('cccccccccccccccc','utf8'), 'aes'),'hex')
  				, encode(encrypt(convert_to('수원시 팔달구 우만동','utf8'),convert_to('cccccccccccccccc','utf8'), 'aes'),'hex')
  				, encode(encrypt(convert_to('rdevnoah@icloud.com','utf8'),convert_to('cccccccccccccccc','utf8'), 'aes'),'hex')
  				, now()
  				, 'ADMIN');
  			
  select * from member;			
  
  -- test key insert
  insert into key values (1, 'abcdefghijklmnop');
  insert into key values (2, 'aaaaaaaaaaaaaaaa');
  insert into key values (3, 'bbbbbbbbbbbbbbbb');
  insert into key values (4, 'cccccccccccccccc');
  
  select * from key;
  
  -- test option_parent insert
  insert into option_parent values(-1, '옵션없음');
  insert into option_parent values(nextval('option_parent_no_seq'), 'SIZE');
  insert into option_parent values(nextval('option_parent_no_seq'), 'COLOR');
  
  select * from option_parent;
  
  -- test option_child insert
  insert into option_child values(-1, '옵션없음', -1);
  insert into option_child values(nextval('option_child_no_seq'), 'XS', 1);
  insert into option_child values(nextval('option_child_no_seq'), 'S', 1);
  insert into option_child values(nextval('option_child_no_seq'), 'M', 1);
  insert into option_child values(nextval('option_child_no_seq'), 'L', 1);
  insert into option_child values(nextval('option_child_no_seq'), 'RED', 2);
  insert into option_child values(nextval('option_child_no_seq'), 'BLACK', 2);
  
  
  select * from option_child;
  
  -- test category_parent insert
  insert into category_parent values(-1, '미지정');
  insert into category_parent values(nextval('category_parent_no_seq'), 'OUTER');
  insert into category_parent values(nextval('category_parent_no_seq'), 'ACC');
  
  select * from category_parent;
  
  -- test category_child insert
  insert into category_child values(-1, '미지정', -1);
  insert into category_child values(nextval('category_child_no_seq'), '티셔츠', 1);
  insert into category_child values(nextval('category_child_no_seq'), '니트', 1);
  insert into category_child values(nextval('category_child_no_seq'), '반지', 2);
  
  select * from category_child;
  
  -- test product insert
  insert into product values(nextval('product_no_seq'), 2, 'code1234', '여름신상 스트라이프 티셔츠', 15000, 'testDescription', now(), 'N', 'Y');
  insert into product values(nextval('product_no_seq'), 3, 'code5678', '실버 더블반지', 16000, 'testDescription', now(), 'N', 'Y');
  insert into product values(nextval('product_no_seq'), 2, 'code9001', '더운 겨울 니트', 32000, 'testDescription', now(), 'Y', 'Y');
  
  select * from product;
  
  -- test product_detail insert
  insert into product_detail values(nextval('product_detail_no_seq'), 150, 1, 5, 1);
  insert into product_detail values(nextval('product_detail_no_seq'), 100, 1, 6, 1);
  insert into product_detail values(nextval('product_detail_no_seq'), 230, 2, 5, 1);
  insert into product_detail values(nextval('product_detail_no_seq'), 250, 2, 6, 1);
  insert into product_detail values(nextval('product_detail_no_seq'), 20, 3, 5, 1);
  insert into product_detail values(nextval('product_detail_no_seq'), 40, 3, 6, 1);
  insert into product_detail values(nextval('product_detail_no_seq'), 40, null, null, 2);
  
  select * from product_detail;
  
  -- test product_image insert
  insert into product_image values(nextval('product_image_no_seq'), 1, 'image location1');
  insert into product_image values(nextval('product_image_no_seq'), 1, 'image location2');
  insert into product_image values(nextval('product_image_no_seq'), 1, 'image location3');
  insert into product_image values(nextval('product_image_no_seq'), 1, 'image location4');
  insert into product_image values(nextval('product_image_no_seq'), 9, 'image location1');
  insert into product_image values(nextval('product_image_no_seq'), 9, 'image location2');
  insert into product_image values(nextval('product_image_no_seq'), 9, 'image location3');
  insert into product_image values(nextval('product_image_no_seq'), 9, 'image location4');
  insert into product_image values(nextval('product_image_no_seq'), 2, 'image location1');
  insert into product_image values(nextval('product_image_no_seq'), 2, 'image location2');
  insert into product_image values(nextval('product_image_no_seq'), 2, 'image location3');
  
  select * from product_image;
  
  -- test order insert
  insert into "order"(no, member_no, order_code, order_date, address, is_member, payment, price, buyer_name, email, status, buyer_tel) 
  	values(nextval('order_no_seq'), 1, 'sampleordercode', now(), '대구시 수성구 시지', 'Y', '카드결제', 56000, '김영호', 'zzagam2@gmail.com', '결제대기', '010-4532-3018');
  
  insert into "order"(no, member_no, order_code, order_date, address, is_member, payment, price, buyer_name, email, status, buyer_tel) 
  	values(nextval('order_no_seq'), 1, 'sampleordercode2', now(), '대구시 수성구 시지', 'Y', '카드결제', 23000, '김영호', 'zzagam2@gmail.com', '결제완료', '010-4532-3018');
  
  insert into "order"(no, member_no, order_code, order_date, address, is_member, payment, price, buyer_name, email, status, buyer_tel) 
  	values(nextval('order_no_seq'), 1, 'sampleordercode2', now(), '대구시 수성구 시지', 'Y', '무통장입금', 23000, '김영호', 'zzagam2@gmail.com', '결제완료', '010-4532-3018');
  
  insert into "order"(no, order_code, order_date, address, is_member, password, payment, price, buyer_name, email, status, buyer_tel)
  	values(nextval('order_no_seq'), 'sampleordercode3', now(), '수원시 팔달구', 'N', '비밀번호1', '무통장입금', 11000, '김영호', 'q77q71@gmail.com', '결제대기', '010-1111-1111');
  
  select * from "order";
  
  -- test order_product insert
  
  insert into order_product 
  	values(19, 4, 1);
  insert into order_product 
  	values(19, 6, 2);
  insert into order_product 
  	values(20, 8, 1);
  insert into order_product 
  	values(21, 10, 1);
  insert into order_product
  	values(40, 6, 3);
  
  select * from order_product;
  
  -- test delivery insert
  insert into delivery 
  	values(19, '배송준비중', '김영호', '대구시 수성구 시지', '010-4532-3018', '부재시 경비실에 맡겨주세요');
  
  insert into delivery 
  	values(20, '배송중', '김영호', '대구시 수성구 시지', '010-4532-3018', '부재시 경비실에 맡겨주세요');
  
  insert into delivery 
  	values(21, '배송완료', '김영호', '대구시 수성구 시지', '010-4532-3018', '부재시 경비실에 맡겨주세요');
  
  insert into delivery 
  	values(40, '배송준비중', '김영호', '수원시 팔달구 우만동', '010-1111-1111', '부재시 경비실에 맡겨주세요');
  
  select * from delivery;
  ```

  