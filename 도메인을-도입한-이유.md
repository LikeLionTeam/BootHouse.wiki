### ✔기존 3계층 아키텍처를 도입 하지 않은 이유

스프링을 처음 배울때 기본적으로 Repository → Service → Controller 계층 순서로 공부를 하고, 당연하게 이러한 구조가 익숙하고 '어떤 장단점이 있는가' 에 대해서는 전혀 생각을 안해보고 사용 했던 구조 였습니다.  제가 추구하는 코드가 무엇인지 다시 한번 생각 해보았고 Presentation, Business, Persistence 계층을 가진 아키텍처에 단점을 조사 해보았습니다.

1. 데이터베이스 위주의 설계를 한다.
2. 동시작업이 어려워 진다. 
3. 도메인 보다는 함수 위주의 절처지향적인 프로그램이 된다.
4. 의존성에 대한 고민을 유도 하지 않는다.
5. 규모가 커질수록 확장성이 떨어 진다.

 이정도로 조사를 해보았는데 제 수준에서 체감이 드는 단점은 3, 4번이 였습니다. 그래서 다음과 같은 구조를 적용시 켰습니다.

### ✔어댑터 패턴

- 의존성 역전을 하기 때문에 서비스 계층과 영속성 계층간의 강결합을 해소 시켜 준다. 
- 특정 기술에 의존적 이지 않고, Testablity도 높아 진다.

### ✔도메인 <서비스란 무엇일까?>

계층을 식별 하는 어노테이션인 @Repository,@Serivce, @Controller 가 무엇인지 한단어로 이야기 해보라고 하면 

- @Repository = 저장소
- @Controller = 제어부
- @Service = 서비스?

서비스만 딱 말 할 수 있는 단어가 떠오르지 않았습니다. 그래서 스프링 공식 깃허브에 서비스에 대한 설명을 주석으로 설명 한 부분을 참고 하였습니다. <br>
```java
/**
 * Indicates that an annotated class is a "Service", originally defined by Domain-Driven
 * Design (Evans, 2003) as "an operation offered as an interface that stands alone in the
 * model, with no encapsulated state."
 *
 * <p>May also indicate that a class is a "Business Service Facade" (in the Core J2EE
 * patterns sense), or something similar. This annotation is a general-purpose stereotype
 * and individual teams may narrow their semantics and use as appropriate.
 *
 * 출처 : https://github.com/spring-projects/spring-framework/blob/main/spring-context/src/main/java/org/springframework/stereotype/Service.java (28~34줄)
 */ 
 
```

중요한 키워드로 해석해보면 서비스란 `DDD에서 정의된 서비스를 지칭하는 어노테이션, 비지니스 서비스 Facade` 라고 설명 되어 있습니다. 현제 제 수준으로 이해한 서비스는   비지니스 로직을 구현하고 수행하는 계층이 아니라 비지니스 로직을 위임하는 계층 즉 `@Repository에서 도메인을 가져와서 도메인에게 일을 시키는 매니저` `역활` 이라고 이해 했습니다. 

### ✔정리
- 도메인이 실제 비지니스 로직을 들고 있기 때문에 서비스계층은 최대한 얇게 유지 할 수 있습니다.
- 특정 기술에 대한 결합도가 낮아지며 비지니스에 대한 강한 응집도 및 관심사 분리 효과를 얻을수 있습니다.
- 유지 보수성이 높아지며 Testablity도 높일 수 있습니다.

### ✔결론

물론 기존 3계층 아키텍처를 이용한 좋은 프로그램도 무수히 많을 것이고 당연히 장점도 있다고 생각하고 프로젝트 규모나 상황에 따라서 어떤 아키텍처를 선택 해야 할지 다르다고 생각합니다.<br> 하지만 전 절차지향적인 코드 보다는 객체지향을 추구하는 코드를 작성 하고 싶었고 위에서 설명드린 '서비스란 무엇인가'에 대한 생각을 토대로 도메인, 어플리케이션 계층을  추가하는것이 장점이 더 많다고 생각해서 `Presentation, Application, Domain, Persistence` 4계층으로 이루어진 프로젝트를 구성하였습니다.