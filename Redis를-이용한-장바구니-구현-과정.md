- Redis는 In Memory DB로서, Key-Value 형태로 데이터를 저장한다. Memory에 저장되기 때문에 Disk에 저장하는 RDBMS보다 매우 빠르고, (통상적으로 메모리는 Disk보다 10<sup>5</sup>배 빠름.) 자체적으로 Hash Table의 형태로 데이터를 저장하기 때문에 Hash의 빠른 속도인 O(1)의 시간복잡도로 데이터를 검색할 수 있다. 
- 회원, 비회원 모두 고유한 세션 값을 가지므로 장바구니의 데이터가 업데이트 될 때마다 그 값을 update해주고, Redis에도 업데이트 한다.
  - 회원 
    1. 세션에 장바구니 정보 저장.
    2. Redis에 세션값을 Key로 Value에 장바구니에 담을 상품정보 저장
    3. 만약 로그아웃 후 로그인 한다면, Redis에 Key:세션값(일반적으로 ID)에 해당하는 Value:상품들을 읽어와 세션에 업데이트한다.
  - 비회원
    1. 세션에만 장바구니 정보 저장



#### 장점

- 장바구니 데이터의 저장을 위한 RDBMS의 부하를 줄인다.
- 결국 세션에 저장된 데이터 하나로, 회원/비회원 모두 주문 처리가 가능하다.
- `패스워드 salt` 테이블과 `개인정보 식별키` 테이블의 경우 단순히 Key:Value로 저장될 수 있다.
  - 가볍고 빠른 Redis 서버를 하나 더 둠으로써 기존의 `패스워드 salt` 테이블의 salt값과, `개인정보 식별키` 테이블의 식별키값 또한 다른 DB 서버에 안전하게 저장할 수도 있다.
- Redis zrank key member 활용으로 장바구니에 많이 담은 랭킹조회도 가능한가(?)
- 세션관리까지 Redis로 구현하는 것 까지의 확장도 노려본다.
- 기존 `장바구니` 테이블 삭제 가능하다.



![redis](https://github.com/rdevnoah/final_shoppingmall/blob/master/images/redis.png?raw=true)

------

#### 개발

- Redis는 이미 로컬에 설치되어 있다.

1. Redis를 사용하기 위해 다음의 dependency를 추가한다.

```xml
		<!-- https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-starter-data-redis -->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-data-redis</artifactId>
			<version>2.1.3.RELEASE</version>
		</dependency>


		<!-- https://mvnrepository.com/artifact/io.lettuce/lettuce-core -->
		<dependency>
			<groupId>io.lettuce</groupId>
			<artifactId>lettuce-core</artifactId>
			<version>5.1.3.RELEASE</version>
		</dependency>
```



2. Redis에 연결한 Client로 java를 사용하기 위해 Lettuce를 사용한다. Spring Boot에서 Redis와 연결할 설정을 위해 다음 Configuration 파일을 추가한다.
   - RedisConfig.java

```java
package com.cafe24.noahshop.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.StringRedisSerializer;

@Configuration
public class RedisConfig {
    @Bean
    public RedisConnectionFactory redisConnectionFactory() {
        LettuceConnectionFactory lettuceConnectionFactory = new LettuceConnectionFactory();
        return lettuceConnectionFactory;
    }
    @Bean
    public RedisTemplate<String, Object> redisTemplate() {
        RedisTemplate<String, Object> redisTemplate = new RedisTemplate<>();
        redisTemplate.setConnectionFactory(redisConnectionFactory());
        redisTemplate.setKeySerializer(new StringRedisSerializer());
        return redisTemplate;
    }
}

```

3. property 파일에 Redis와 Lettuce를 위해 다음을 기입한다.

   application.properties

```properties
# Redis Config
spring.redis.lettuce.pool.max-active=10
spring.redis.lettuce.pool.max-idle=10
spring.redis.lettuce.pool.min-idle=2
spring.redis.port=6379
spring.redis.host=127.0.0.1
spring.data.redis.repositories.enabled=true
```

4. Redis에 데이터를 입력할 때, JPA와 같은 형식으로 입력하기 위해 Vo를 만들고 `@RedisHash` 어노테이션을 붙이고, Redis 내에서 key값으로 구분할 값을 지정하기 위해 식별값에 `@Id` 를 붙인다. 

```java
package com.cafe24.noahshop.vo;


import org.springframework.data.annotation.Id;
import org.springframework.data.redis.core.RedisHash;

import java.util.List;

@RedisHash("cart")
public class CartVo {

    @Id
    private Long memberNo;

    private String productInfo;

  . . .

```

5. Redis와 연결하고, Redis 저장소에 데이터를 저장하기 위해 `CrudRepository` 를 상속하여 `cartRepository` 를 선언한다. 필요한 메소드는 모두 구현되어 있다.

   CartRepository.java

```java
@Repository
public interface CartRepository extends CrudRepository<CartVo, String> {
}
```

6. Service에서 Dao처럼 사용하기위해 주입받고, save 메소드를 통해 vo를 저장한다.

   CartServiceImpl.java

```java
		@Autowired
    private CartRepository cartRepository;

    @Override
    public boolean addCart(CartVo vo) {
        // redis add
        cartRepository.save(vo);
        return false;
    }
```



7. 테스트 insert 코드를 실행한 뒤 terminal을 통해 데이터의 저장 상태를 확인하면 아래와 같다.

   ![keys](https://github.com/rdevnoah/noahshop/blob/master/images/keys.png?raw=true)

   `keys *` 를 통해 id 로 지정한 no가 제대로 들어갔는지 확인한다.





![hgetall](https://github.com/rdevnoah/noahshop/blob/master/images/hgetall.png?raw=true)

​		`hgetall` 명령을 통해, 데이터의 저장 형태를 확인한다.



- insert할 준비는 다 되었고, 나머지 구현은 데이터를 가져오고, 로그인 시에 String 값으로 아래의 형태처럼 저장된 데이터를 가져오 Parsing 한 뒤, session에 fetch 하는 로직만 추가하면 된다.

  `6,19:7,20:` - `상품번호,수량:상품번호,수량:`

#### 완료된 구성도

![redis2](https://github.com/rdevnoah/noahshop/blob/master/images/redis2.png?raw=true)

- Redis에 저장하는 데이터는 회원의 세션에 저장 될 상품번호, 수량이다. 

- 현재 이 구성에서 다른 모든 데이터는 Backend API를 통해 DB로 저장된다.

- 하지만, Redis에 저장된 데이터는 세션과만 연관되어 있는 상황이다. 과연, Backend에 Redis를 붙여 노는게 의미가 있는 일일까? 

  - Frontend와 Backend 간에도 통신하는데 비용이 소모된다. 굳이 Backend에 둘 것 없이 Frontend에 Redis를 두는 것이 더 옳다고 생각한다.

    ![redis3](https://github.com/rdevnoah/noahshop/blob/master/images/redis33.png?raw=true)

  - 하지만 로직 개념으로 살펴보면 장바구니는 전체 어플리케이션의 중요한 서비스 중에 하나이다. 모든 서비스들을 Backend 서버에서 데이터를 얻어오는 형식으로 구현하였으므로, 중요한 비즈니스 로직인 장바구니도 Backend의 서비스가 되어야 하진 않을까?