#### 기존 목표 MSA (Micro Service Architecture)

![MSA](https://github.com/rdevnoah/noahshop/blob/master/images/MSA.png?raw=true)

- 서비스들은 최대한 Micro하게 리소스를 DB로부터 가져오는 별개의 API 서버로 실행한다.
- 제각각의 UI를 제공하는 다른 Application들은 Micro Service를 이용하기 위해 API Gateway를 통과해야 한다.
- API Gateway에서 요청에 맞는 적절한 MicroService로 요청을 보내고 응답 받은 뒤 다시 App으로 돌려준다.
- API Gateway는 SpringBoot Application으로, Netfilx의 Zuul을 활용하여 Spring Cloud를 구현하는것으로 구성할 수 있다.
- 각 Micro Service는 독립적이므로, 서로 다른 언어의 프레임워크로 구현하여도 상관없는 장점이 있다. (Django, Flask, SpringBoot)
- 하지만, 모두 개별 Rest API 통신이므로, 기존의 단일(monolithic) service보다 느릴 수 있다.

------



### 현재 구성

- 각 Service에 필요한 데이터는 모두 Backend의 API서버와의 통신을 통한다.
- API Gateway 없이, Frontend에서 필요한 데이터는 모두 API Server를 통해서만 가져온다.



![MSA2](https://github.com/rdevnoah/noahshop/blob/master/images/MSA2.png?raw=true)

- BackEnd API Server는 하나의 mvc 구조를 갖는 형태로, Spring Boot로 구현한다. Frontend UI Server와 독립적이므로, Frontend UI Server와 같지 않은, 서비스 구현에 적절한 어떤 프레임워크로 구현하여도 상관없다.
  - Frontend에서 보낸 request를 Backend의 Controller에서 분배하여 service를 호출한다.
- Frontend UI Server 또한 Spring Boot로 구현한다.



#### Thinking

1. 지금은 두번째 구성으로 바뀌어 Monolithic한 서비스가 되었지만, 기존 목표 MSA로 구현한다면 생길 수 있는 문제점들이 몇가지 있었다.
   1. 만일 서비스들 끼리 서로 연관된 비즈니스 로직이 있다면, 서로 다른 session인 DataSource 연결을 어떻게 Transaction 처리할까? 
      - 회사 DB 교육 오신 팀장님께 여쭤본 결과, 서로 다른 DataSource 를 사용하되, GateWay 쪽에 Queue 자료구조를 하나 두고, 순차적으로 처리가 완료되게 하고, 앞 쿼리가 실행 완료되고 뒷 쿼리가 실행 완료되며, 큐에 들어온 모든 쿼리가 수행완료되지 않으면 앞선 쿼리들은 롤백 시키는 형식으로 sync를 맞출 수 있다.

------

### Enhanced

- 제대로 된 MSA를 하거나, 현업에서 특정 기능 혹은 서비스에 대한 API서버를 만들어 붙이는 개념을 익히기 위해서는 쇼핑몰의 기능을 서비스별로 나누어 개별적인 API 서버를 두어야 하는 것이 옳다. 하지만, 마지막 쇼핑몰 과제에서는 noahshop이라는 쇼핑몰 하나를 개별 단위의 MicroService라고 생각하고 만들어 Front와 붙이는 작업으로 축소한다.
- **서비스 단위로 나누어 MicroService를 만드는 것 -> API Server를 만들어 Front에 붙여보는 것으로 간접경험한다.