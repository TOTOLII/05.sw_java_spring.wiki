* 스피링 컨테이너 생명주기         
  컨테이너 생성 ```GenericXmlApplicationContext ctx = new GenericXmlApplicationContext()```      
  컨테이너 설정 ```ctx.load("classpath:applicationCTX.xml");```     
  컨테이너 사용 ```Student strudent = ctx.getBean("student", Student.class);```     
  컨테이너 종료 ```ctx.close();```      
      
* 스프링 빈 생명 주기      
  두가지 방법이 존재한다      
  1. implements InitializingBean, DisposableBean       
     InitializingBean은 빈 초기화 과정인 변수명.refresh();에서 afterPropertiesSet()으로 호출되고     
     DisposableBean은 빈 소멸 과정인 변수명.close();에서 destroy()로 호출된다.      
     변수명.close()의 경우 컨테이너가 소멸하는 단계인데, 컨테이너가 소멸하면 빈도 자동 소멸된다.      
     이 때 빈만 소멸시키고 싶다면 destroy() API를 이용하면 된다.     
        
  2. 어노테이션인 @PostConstruck, @PreDestroy를 사용하는 방법     
     @PostConstruct은 빈 초기화 과정인 변수명.refresh();에서 호출됨     
     @PreDestroy은 빈 소멸 과정인 변수명.close();에서 호출된다.     
          
       
* 스프링 빈 범위(scope)     
  스프링 컨테이너와 빈이 생성 될 때, 생성된 스프링 빈은 범위(scope)를 가지고 있다.     
  범위란 쉽게 생각해서 해당하는 객체가 어디까지 영향을 미치는지 결정하는 것.        
  스프링에서 xml이 bean을 이용해 객체(construct)를 생성한 다음,       
  get.bean으로 가지고 와서 .set필드를 사용해 속성값을 변경해도       
  원래있던 값을 덮어 씌우는게 아니다. 따라서 여러객체를 만들어 가지고 와도      
  객체가 가지고 있는 원본 주소값은 같기 때문에 서로 같다고 볼 수 있다.      
  **자바와 다르기 때문에 주의해야 한다.**