#### 과제

1. 쇼핑몰 고객의 사용자 시나리오를 작성해주세요

   ㄴ 순서도와 같이 다이어그램으로 표시하여 주세요.

   Tip. 

   > 머리속에서 쇼핑몰에서 상품을 주문하고 확인한다고 생각하고 그 절차를 먼저 표현해보세요.
   >
   > 사용자 시나리오를 구성하며 실제 서비스에서 필요한 데이터와 숨겨진 데이터를 표현해보세요.

2. 쇼핑몰 데이터베이스를 설계하고 ERD와 테이블 및 각 컬럼의 정보를 작성해주세요.

   ㄴ 전체 테이블과 컬럼, 인덱스를 포함합니다.

   ㄴ ERD를 다이어그램으로 표시합니다.

   Tip.

   > 개인정보는 암호화 해야 합니다. DB 암보호화 함수를 고려해보세요.
   >
   > 확장과 성능을 고려해야합니다. 데이터 정규화에서 반드시 이를 고려해주세요.

#### 제출기한 및 방법

1. 제출기한

   > 목요일 자정전까지 1차제출
   >
   > 금요일 자정전까지 2차제출

2. 제출방법

   > github 위키에 자성하여 URL을 잔디를 통해서 전달해주세요.

3. 평가방법

   > 제출된 과제에 대해 주관적으로 평가합니다.
   >
   > ㄴ 평가된 결과는 차주 월요일날 상위 3명에 대해 공개합니다.



------

### Progress



#### Issue

- 비회원의 장바구니, 주문처리는 어떻게 할 것인가?
- 장바구니의 저장은 어떻게 할 것인가? (session, cookie, DB…etc)
- 상품의 옵션처리는 어떻게 할 것인가?
- 암호화 처리는 어떻게 할 것인가?





## 과제 1. 쇼핑몰 고객의 사용자 시나리오를 작성해주세요 - 순서도와 같이 다이어그램으로 표시하여 주세요.



![usecase](https://github.com/rdevnoah/final_shoppingmall/blob/master/images/usecase.png?raw=true)

### 필수 기능 및 Simple Scenario

##### 고객(회원, 비회원) 필수기능

- **회원가입** : 고객은 회원가입할 수 있다.
- **상품목록** : 고객은 상품목록을 확인할 수 있다.
- **상품주문** : 고객은 상품을 주문할 수 있다.
- **주문결제** : 고객은 주문한 상품을 결제할 수 있다.
- **장바구니** : 고객은 상품을 장바구니에 담을 수 있다.
- **주문내역** : 고객은 주문내역을 확인할 수 있다.

##### 관리자 필수 기능

- **상품관리** : 관리자는 상품을 등록하고 진열할 수 있다.
- **고객관리** : 관리자는 고객정보를 확인하고 관리한다.
- **주문관리** : 관리자는 주문정보를 확인하고 관리한다.
- **재고관리** : 관리자는 상품/진열관리를 통해 재고관리를 할 수 있다.

------

### Detail Scenario

필수 기능의 상세한 시나리오를 작성하며 필요한 데이터들을 선별한다. 각 시나리오별로 **화면에 표현되어야 할 데이터**, **화면에 데이터를 표현하기 위해 필요한 데이터** 등을 정리한다. 

시나리오별 중복된 데이터도 구현 시 편이성을 위해 모두 표기한다.



#### 1. 상품목록

<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>상품목록</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>고객은 상품 목록을 확인한다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>회원, 비회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>고객은 상품 목록을 통해 상품을 쇼핑할 수 있다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1. 메인 페이지의 상품 목록을 확인한다.<br>
2. 카테고리별로 상품 목록을 확인한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1.1 고객은 사이트에 방문하여 메인페이지를 확인한다.<br>
1.2 관리자가 등록한 메인 상품들 8개를 확인한다.<br>
1.3 판매량 순위별로 상품들을 확인한다.<br>
2.1 카테고리별로 상품들을 확인한다.<br>
2.2 각 카테고리별 상품들 또한 메뉴 이동 시 순위로 확인한다.</td>
  </tr>
</table>

- 메인상품표시 확인 된 상품 8개의 상품 정보 - 상품 이미지, 상품명, 사이즈, 상품 색상값, 가격, 등록일(신상품 표시)
- 주문상품 수량 상위 12위의 상품 정보 - 상품 이미지, 상품명, 사이즈, 상품 색상값, 가격, 등록일(신상품 표시)
- 카테고리 정보 - 카테고리번호, 카테고리명
- 그 아래로 적당한 상품들의 상세정보

##### 상품 정보 - 상품코드, 상품 이미지, 상품명, 옵션 - 사이즈, 옵션 - 색상, 가격, 등록일(신상품 표시), 상품주문수량

------



#### 2. 회원가입

<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>회원가입</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>비회원 사용자는 회원가입한다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>비회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>비회원 사용자는 쇼핑몰을 이용하기 위해 회원가입한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1. 쇼핑몰에 방문 후 회원가입한다.<br>
2. 주문 시에 회원가입 한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1.1 쇼핑몰 방문 후 회원가입 버튼을 선택한다.<br>
1.2 필요정보들을 입력한 뒤 회원가입한다.<br>
2.1 비회원은 주문시에 회원가입할 수 있다.</td>
  </tr>
</table>

##### 아이디, 비밀번호, 이름, 연락처, 주소, 이메일

------



#### 3. 상품검색

<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>상품검색</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>고객은 상품을 검색한다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>회원, 비회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>고객은 상품을 상품명, 상품코드로 검색한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1. 상품명으로 검색한다.<br>
2. 상품코드로 검색한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1. 검색은 쇼핑몰 메뉴에 위치한다.<br>
2. 상품명, 상품코드 통합 검색된다. <br>
3. 검색결과는 상품목록과 같은 형태로 확인할 수 있다.<br>
4.1 검색결과가 포함된 카테고리들을 확인할 수 있다.<br>
4.2 원하는 카테고리별로 검색결과들을 확인할 수 있다.</td>
  </tr>
</table>

- 검색시 : 상품명, 상품코드
- 검색결과시 
  - 상품 정보 : 상품 이미지, 상품명, 옵션 - 사이즈, 옵션 - 색상, 가격
  - 카테고리 정보 : 카테고리번호, 카테고리명, 카테고리별 검색결과 개수

##### 상품 이미지, 상품명, 옵션 - 사이즈, 옵션 - 색상, 가격

##### 카테고리번호, 카테고리명, 카테고리별 개수

------





<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>상품 상세보기</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>고객은 원하는 상품을 상세보기한다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>회원, 비회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>비회원은 구매를 원하는 상품을 선택하여 상세보기 한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1. 고객은 상품들 중 자세히 보고싶은 상품을 상세보기 한다.<br>
2. 상세보기를 통해 구매, 장바구니, 위시리스트 세 가지를 선택할 수 있다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1.1 고객은 카테고리별로 아이쇼핑을 진행한다.<br>
1.2 자세히 보고 싶거나, 구매를 원하는 상품은 이미지를 클릭하여 상세보기를 할 수 있다.<br>
2.1 상세보기에서 상품의 자세한 정보를 확인하고, 관리자가 등록한 이미지, 사이즈 등을 확인한다.<br>
2.2 구매 , 장바구니의 경우 상품의 필수 선택 정보를 선택한 후 진행할 수 있다.<br>
2.3 위시리스트의 경우 필수 선택정보는 필요없다.</td>
  </tr>
</table>

##### 상품코드, 상품명, 상품이미지, 상품설명, 가격, 옵션 - 사이즈, 옵션 - 색상, 진열수량

------



<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>상품 주문</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>고객은 상품을 주문한다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>회원, 비회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>고객은 원하는 상품을 주문한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1. 회원은 상품 하나를 구매할 수 있다.<br>
2. 비회원은 상품 하나를 구매할 수 있다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1.1 회원은 원하는 상품을 상세보기한다.<br>
1.2 회원은 원하는 상품의 필수옵션을 선택한 뒤 주문버튼을 누른다.<br>
1.3 필수 사항 기입 후 주문 완료한다.<br>
2.1 비회원은 원하는 상품을 상세보기한다.<br>
2.2 비회원은 원하는 상품의 필수옵션을 선택한 뒤 주문버튼을 누른다.<br>
2.3 회원가입, 비회원 주문 중 비회원 주문을 선택한다.<br>
2.4 피수 사항 기입 후 주문 완료한다.</td>
  </tr>
</table>

- 상품 정보 : 상품코드, 상품명, 옵션 - 사이즈, 옵션 - 색상, 가격, 주문수량
- 회원/비회원 여부
- 주문
  - 비회원 : 주문자명, 주문자주소, 주문자연락처, 주문자이메일, 주문비밀번호
  - 회원 : 이름, 주소, 연락처, 이메일
- 배송
  - 비회원 : 수신자명, 배송주소, 수신자연락처, 배송메세지
  - 회원 : 수신자명, 배송주소, 수신자연락처, 배송메세지

##### 주문상품정보 : 주문번호, 진열상품번호, 상품코드, 상품명, 옵션 - 사이즈, 옵션 - 색상, 가격, 주문수량

##### 회원정보 : 이름, 주소, 연락처, 이메일









<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>주문 결제</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>고객은 상품 or 상품들을 구매하여 결제할 수 있다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>회원, 비회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>비회원은 주문한 상품을 결제할 수 있다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1. 고객은 주문한 상품을 결제한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1.1 주문과 결제는 함께 이뤄진다. </td>
  </tr>
</table>

##### 주문가격, 결제방식



<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>장바구니, 위시리스트</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>고객은 원하는 상품을 장바구니, 위시리스트에 담을 수 있다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>회원, 비회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>고객은 원하는 상품을 한번에 주문, 혹은 추후에 주문하기 위해 장바구니, 위시리스트에 담는다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1. 장바구니에 담는다.<br>
2. 위시리스트에 담는다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1.1 고객은 원하는 상품을 상세보기한다.<br>
1.2 고객은 원하는 상품을 필수 옵션까지 선택한 뒤 장바구니에 담는다.<br>
2.1 고객은 원하는 상품을 상세보기한다.<br>
2.2 고객은 원하는 상품을 위시리스트에 담는다.</td>
  </tr>
</table>

##### 회원/비회원 여부

- 고객정보
  - 회원 : 아이디
  - 비회원 : session_sessionid or 쿠키값 발급

##### 고객정보 : 아이디

##### 상품정보 : 진열상품번호, 주문수량

------





<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>장바구니 주문</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>고객은 장바구니에 담긴 상품들을 주문할 수 있다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>회원, 비회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>회원, 비회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1. 고객은 장바구니 전체 혹은 일부분만 선택하여 구매할 수 있다.<br>
2. 고객은 장바구니에 담긴 상품의 옵션을 변경할 수 있다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1.1 장바구니로 이동한다.<br>
1.2 장바구니에 담긴 상품중 원하는 상품을 선택하고 주문한다.<br>
1.3 장바구니에 담긴 상품 전체를 주문한다.</td>
  </tr>
</table>

***장바구니 -> 주문 -> 주문상품 순으로 테이블 업데이트***

- 상품 정보 : 상품코드, 상품명, 옵션 - 사이즈, 옵션 - 색상, 가격, 주문수량
- 회원/비회원 여부
- 주문
  - 비회원 : 주문자명, 주문자주소, 주문자연락처, 주문자이메일, 주문비밀번호
  - 회원 : 이름, 주소, 연락처, 이메일
- 배송
  - 비회원 : 수신자명, 배송주소, 수신자연락처, 배송메세지
  - 회원 : 수신자명, 배송주소, 수신자연락처, 배송메세지

##### 주문상품정보 : 주문번호, 진열상품번호, 상품코드, 상품명, 옵션 - 사이즈, 옵션 - 색상, 가격, 주문수량

##### 회원정보 : 이름, 주소, 연락처, 이메일

------



<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>마이페이지 - 위시리스트 주문</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>고객은 위시리스트에 담긴 상품을 주문한다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>회원, 비회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>고객은 위시리스트의 상품들을 장바구니로 옮기거나 바로 주문한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1. 고객은 위시리스트의 상품들을 장바구니로 옮긴다.<br>
2. 고객은 위시리스트의 상품들을 바로 구매한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1.1 고객은 위시리스트 상품들 중 장바구니로 옮길 상품들의 옵션을 선택한다.<br>
1.2 옵션이 선택된 상품들을 장바구니로 옮긴다.<br>
2.1 고객은 위시리스트 상품들 중 주문할 상품들의 옵션을 선택한다.<br>
2.2 옵션이 선택된 상품들을 주문한다.</td>
  </tr>
</table>



------



<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>마이페이지 - 주문내역1</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>비회원은 주문내역을 확인한다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>비회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>비회원은 마이페이지의 메뉴를 통해 주문내역을 확인할 수 있다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1.비회원이 주문내역을 확인한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1.1 비회원은 마이페이지를 선택한 뒤 주문내역 메뉴를 선택한다.<br>
1.2 비회원은 주문내역을 확인흔다.</td>
  </tr>
</table>

- 입력값 : 주문자명, 주문번호, 주문비밀번호
- 결과값 : 주문번호, 주문일자, 주문자명, 주문상태, 주문금액, 결제수단, 주문상품정보

##### 주문정보 : 주문번호, 주문일자, 주문자명, 주문상태, 주문금액, 결제수단, 배송정보

##### 주문상품정보 : 상품명, 상품코드, 옵션, 주문수량, 상품가격

------



<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>마이페이지 - 주문내역2</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>회원은 마이페이지에서 주문 내역을 확인할 수 있다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>회원은 주문 내역을 확인할 수 있다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1. 회원은 주문내역을 확인할 수 있다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1.1 회원은 마이페이지에서 주문 내역을 확인할 수 있다.<br>
1.2 주문내역은 기간별로 확인할 수 있다.<br>
1.3 주문내역은 취소/반품/교환 내역으로 확인할 수 있다.<br>
1.4 주문상품의 상세보기를 할 수 있다.</td>
  </tr>
</table>

##### 주문정보 : 주문번호, 주문일자, 주문자명, 주문상태, 주문금액, 결제수단, 배송정보

##### 주문상품정보 : 상품명, 상품코드, 옵션, 주문수량, 상품가격

------





<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>마이페이지 - 회원정보수정</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>회원은 회원정보를 수정한다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>회원은 회원정보를 수정할 수 있다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1. 마이페이지에서 회원정보를 수정한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1.1 회원은 로그인한다.<br>
1.2 마이페이지를 선택한 뒤 회원정보 메뉴를 선택한다.<br>
1.3 수정할 수 있는 회원정보를 수정기입한다.<br>
1.4 수정을 완료하기 위해 비밀번호를 입력한다.</td>
  </tr>
</table>





## 과제 2. 쇼핑몰의 데이터베이스를 설계하고 ERD와 테이블 및 각 컬럼의 정보를 작성해주세요.

과제 1.의 Usecase Diagram을 통해 필수 기능의 Usecase Scenario를 작성하였으며, 작성한 Scenario 별로 표현해야할 데이터, 필요한 데이터를 나열하였다. 

이를 바탕으로 필요한 테이블을 정의하였으며, 테이블의 정규화를 통해 아래의 ERD가 완성되었다.



![erd-ver1](https://github.com/rdevnoah/final_shoppingmall/blob/master/images/erd_ver1.png?raw=true)



### 주요 테이블 관계

![relation1](https://github.com/rdevnoah/final_shoppingmall/blob/master/images/relation1.png?raw=true)



#### `장바구니`

- `장바구니` 테이블은 관계-개체 테이블과 장바구니 테이블 역할을 동시에 할 수 있는 테이블이다.
- 비회원의 경우 세션, 혹은 쿠키에 저장되어 있던 상품들의 정보가 주문할 시에 바로 주문으로 이동하게 된다.
- 비회원이 장바구니에 담은 상품은 회원 가입시에 `장바구니` 테이블로 이동한다.

#### `진열상품`

- 관리자가 등록한 상품들 중 실제로 판매 진열할 상품을 저장하는 테이블이다. 고객이 주문하는 상품과 수량은 진열상품의 수량에서 제한다.

#### `주문상품`

- `주문  `  테이블과  `진열상품` 테이블을 연결하는 관계-개체 테이블로서, 주문이 포함하고 있는 상품을 조회할때나, 각 상품이 포함된 주문들을 조회할 때 사용된다.

------

![relation2](https://github.com/rdevnoah/final_shoppingmall/blob/master/images/relation2.png?raw=true)

#### `배송` 

- `주문` 테이블과 `배송` 테이블의 경우, 제 2정규화에 위배되는 관계이다. 하지만 로직 상 주문 번호에 따른 배송 정보만을 보여주는 상황을 위해 남겨두었다.
- 추후에 통합 가능하다.



------



![relation3](https://github.com/rdevnoah/final_shoppingmall/blob/master/images/relation3.png?raw=true)

#### `상품`

- 상품설명 : 추후에 Text Editor를 통해 파싱 된 html을 저장한다. Text Editor에서 업로드 하는 이미지들의 관리는 추가기능이다.
- 메인표시유무 : 관리자가 메인에 표시할 상품을 선택한다. 

#### `상품` `상품상세` 

- `상품상세정보`  는 상품의 옵션(색상, 사이즈..etc) 등을 포함하는 테이블이다. 
- 각 옵션에 맞는 상품의 재고 수량을 포함하고 있으며, `진열상품` 테이블과 연결되어 있어 관리자가 상품의 진열을 원하면 재고수량에서 제해진다.

#### `상위옵션` `하위옵션` 

- `상위옵션` : 색상, 사이즈와 같은 큰 범위의 옵션을 포함한다.
- `하위옵션` : 색상의 종류, 사이즈의 종류와 같은 작은 단위의 옵션을 포함한다.



------

![relation4](https://github.com/rdevnoah/final_shoppingmall/blob/master/images/relation4.png?raw=true)

#### `패스워드salt` `개인정보식별키` 

- `패스워드 salt` : 패스워드의 경우 **단방향 해시함수** 와 salt 및 iteration을 통해 생성된 digest가 DB에 저장된다. 그 때, 각 사용자마다 서로 다른 salt 값을 부여하며, 그 값이 저장되는 테이블이다.
- `개인정보 식별키` : 패스워드를 제외한 개인정보의 경우 복호화가 이뤄지는 양방향 해시함수가 사용된다. 단방향과 마찬가지의 방식으로 digest가 생성되며 그 때 필요한 key 값을 사용자마다 다르게 부여하여 사용한다. 
- `패스워드salt` 와 `개인정보식별키` 의 경우, 다른 DB에 저장하는 것을 고려해야 할 것으로 생각된다. 따라서 기존 테이블 관계에는 포함시키지 않았으며, 추후 저장할 곳을 고려해본다.

------



#### ERD의 지속적인 Refactoring

ERD Diagram은 차주의 과제 (**2주차-가상 데이터 처리 모델링** ) 을 수행하며 각 테이블과 그 컬럼들의 필요성에 대해 파악하며 지속적으로 Refactoring 한다. 

------



### 개인정보 암호화

사내 쇼핑몰 센터의 쇼핑몰 운영 참고글([link](https://ecsupport.cafe24.com/article/쇼핑몰-운영/1/1725/?page=))를 참고하여, 암호화 하는 데이터를 선정하였다. 암복호화가 가능한 가역(양방향) 알고리즘으로 AES-128을, 복호화가 불가능한 비가역(단방향) 알고리즘으로 SHA-256을 사용한다.

#### 단방향 처리 : 사용자 패스워드

단방향 처리의 경우, 단순 SHA-256 해시 함수를 이용하는 것이 아닌, Adaptive Key Derivation Function을 사용한다. Salting과 Key Stretching(iteration)을 반복하여 패스워드를 저장한다. Spring에서 널리 쓰이는 Adaptive Key Derivation Function으로는 PBKDF2와 Bcrypt가 있으며, 이번 프로젝트에서는 PBKDF2를 활용한다.

데이터 테이블 `패스워드 salt` 테이블은 각 회원마다 발급받은 고유 key 값을 저장하는 테이블로서 기존 데이터베이스에 두는 것은 다소 위험하다고 생각된다. 추후 Redis를 통한 장바구니 구현이 완료되면, Redis 서버에 따로 저장한다.

##### References

원본 ([link](https://patrickmn.com/security/storing-passwords-securely/))

스터디 정리글 ([link](https://github.com/hanseonghye/finalFirstTeamInCafe24/wiki/Password-Security))



#### 양방향 처리 : 이름, 비밀번호, 주소, 연락처, 이메일 + (주문,배송정보)

양방향 처리가 되는 데이터들은 암호화는 되어야 하지만 사용자에게 보여져야 하는 데이터이다. 따라서 복호화가 가능해야하며, 암복호화가 가능한 함수 도입을 통해 해결한다. 현재 프로젝트의 구성상 **(1)Spring 코드상에 암호화 로직을 추가하는 방법**, **(2)Mybatis Framework의 TypeHandling을 추가하는 방법**, **(3)PostgreSQL의 추가 모듈을 사용하는 방법** 세가지를 고려해볼 수 있다.

쿼리의 select와 insert문을 통해 바로 암복호화가 가능한 방법인 (2), (3) 을 통해 구현하며, 그 중 성능이 더 나은 방안으로 도입한다. 

##### 두 가지 방안의 간단한 Mok DB와 Mok Test는 [링크](https://github.com/rdevnoah/final_shoppingmall/wiki/MyBatis-vs-postgreSQL-%EC%95%94%ED%98%B8%ED%99%94-%EC%84%B1%EB%8A%A5-%EB%B6%84%EC%84%9D)에 정리한다.



## Appendix.

#### 비회원, 회원의 장바구니 처리 방식의 문제점

- 회원/비회원의 분할된 장바구니 저장 방식으로 인해 비즈니스 로직이 복잡해질 수 있다.

  회원의 경우 `장바구니` 테이블을 통해 RDBMS에 지속적으로 저장되어 관리되고 비회원은 세션 or 쿠키에 저장되는 휘발성을 가진다. 하지만 두 시나리오 모두 ***상품주문*** 이라는 동일한 로직을 향한다. 결국 ***장바구니*** 라는 하나의 기능을 위해 적어도 두 가지의 비즈니스 로직이 ***상품주문*** 으로 향해야 한다.

#### 동일한 로직을 타고 상품을 주문할 수 있게 하는 방안

1. 비회원의 장바구니 데이터도 회원 장바구니와 같이 관리한다?

   - `장바구니` 테이블은 `회원` 테이블과 `진열상품` 테이블에 **종속적**이다. 비회원 테이블을 추가하고, 비회원 테이블에도 종속적인 관계를 형성하여 `장바구니` 하나의 테이블에서 구분짓는다. 

     ㄴ 스키마의 많은 변화가 필요.

2. 비회원의 장바구니 테이블을 따로 관리한다?

   - 현재의 `장바구니` 테이블은 회원에 종속적이므로, 비회원에 종속적인 비회원 장바구니 테이블을 만든다.

     ㄴ 로직의 복잡함은 여전함.

3. 회원, 비회원의 장바구니 데이터를 모두 세션 or 쿠키에 저장한다!

   - 회원/비회원 모두 세션 or 쿠키에서 장바구니를 관리한다. 
   - 하지만 포인트는 세션이 만료되고 나서도 회원의 장바구니는 유지되어야하는 점이다.
   - 그렇다면 회원의 세션에 저장된 장바구니 데이터의 Snapshot이 저장되고, 
   - 회원은 로그인 할때마다 Snapshot을 읽어 다시 세션에 저장하는 로직을 분리 처리하여, 동일한 로직으로 주문처리가능하게 한다.



#### In Memory DB(Redis) 활용하기

-  Redis는 In Memory DB로서, Key-Value 형태로 데이터를 저장한다. Memory에 저장되기 때문에 Disk에 저장하는 RDBMS보다 매우 빠르고, (통상적으로 메모리는 Disk보다 10<sup>5</sup>배 빠름.) 자체적으로 Hash Table의 형태로 데이터를 저장하기 때문에 Hash의 빠른 속도인 O(1)의 시간복잡도로 데이터를 검색할 수 있다. 
- 회원, 비회원 모두 고유한 세션 값을 가지므로 장바구니의 데이터가 업데이트 될 때마다 그 값을 update해주고, Redis에도 업데이트 한다.
  - 회원 
    1. 세션에 장바구니 정보 저장.
    2. Redis에 세션값을 Key로 Value에 장바구니에 담을 상품정보 저장
    3. 만약 로그아웃 후 로그인 한다면, Redis에 Key:세션값(일반적으로 ID)에 해당하는 Value:상품들을 읽어와 세션에 업데이트한다.
  - 비회원
    1. 세션에만 장바구니 정보 저장



![redis](https://github.com/rdevnoah/final_shoppingmall/blob/master/images/redis.png?raw=true)





#### 장점

- 장바구니 데이터의 저장을 위한 RDBMS의 부하를 줄인다.
- 결국 세션에 저장된 데이터 하나로, 회원/비회원 모두 주문 처리가 가능하다.
- `패스워드 salt` 테이블과 `개인정보 식별키` 테이블의 경우 단순히 Key:Value로 저장될 수 있다.
  - 가볍고 빠른 Redis 서버를 하나 더 둠으로써 기존의 `패스워드 salt` 테이블의 salt값과, `개인정보 식별키` 테이블의 식별키값 또한 다른 DB 서버에 안전하게 저장할 수도 있다.
- Redis zrank key member 활용으로 장바구니에 많이 담은 랭킹조회도 가능한가(?)
- 세션관리까지 Redis로 구현하는 것 까지의 확장도 노려본다.
- 기존 `장바구니` 테이블 삭제 가능하다.



#### Todo

- Redis 설치 

- Spring - Redis 연동
  - Spring Data Redis - [link](https://spring.io/projects/spring-data-redis)
- J2EE Session, Spring Session 
- 테스트 환경 구축

- **ERD 다시 생각 ~ 늦어도 7/9까지**
