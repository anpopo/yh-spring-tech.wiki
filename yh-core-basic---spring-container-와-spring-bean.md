# spring container
```java
    new AnnotationConfigApplicationContext(AppConfig.class);
```
- 해당 코드를 통해서 새로운 ApplicationContext 를 생성하면 스프링 컨테이너가 생성
- 스프링 컨테이너가 초기화 되면서 스프링 빈 저장소가 초기화 됨

- 스프링 빈 저장소가 초기화 된 후 넘겨온 AppConfig.class 를 사용해서 key:value 쌍으로 스프링 빈 저장소에 데이터 저장
- 빈의 이름은 무조건 항상 다른 이름을 부여해야 한다 -> 단순하고 명확하게 문제를 해결

- 의존성 그래프를 따라서 빈 의존 관계 설정, 의존 관계 주입
- 스프링은 빈을 생성하고, 의존 관계를 주입하는 단계가 나누어 져 있다.
  - 하지만 자바 코드로 호출하면 빈의 생성과 의존 관계 주입이 동시에 이루어진다.


