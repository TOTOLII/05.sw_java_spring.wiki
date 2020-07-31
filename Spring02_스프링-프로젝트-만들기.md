* 이클립스에서 스프링 설치     
  이클립스 help창 > marketplace > STS 검색 > 모두 다 선택 후 설치       
     
* spring project를 생성하는 방법     
  프로젝트 탐색기에서 우클릭 new > Spring 검색 > Spring Legacy Project 선택 > Simple Spring Utility Project 선택      
      
* DI(Dependency Injection)와 IOC 컨테이너       
  여태까지는 A객체 안에서 B,C 객체를 생성하려면       
  new라는 생성자를 이용해 new B(), new C()로 생성했지만,      
  스프링의 경우에는 A에는 setter() or construct()를 입력하고     
  B, C객체를 외부에서 생성하여 A객체에 넣어준다.     
  이런 것을 Bependency Injection 이라고 하는데       
  이는 외부에서 의존하는 객체를 주입하는 방법이다.      
          
  A라는 객체에서 B, C의 객체가 필요할 때     
  A는 setter b()로 외부에서 생성된 b의 값을 받아오거나     
  생성자인 construckt(b)로 b의 값을 받아온다.         
  IOC컨테이너란 위의 과정에서 생성된 b의 값이나 c의 값등   
  외부에서 생성된 객체를 부품이라고 보는데    
  이런 부품들을 모아놓은 것이 IOC 컨테이너 이다.      
          
  **결국 스프링이란 부품을 생성하고 조립하는 라이브러리 집합체 라고 할 수 있다.**