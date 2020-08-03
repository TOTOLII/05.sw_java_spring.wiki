* XML파일을 이용한 DI설정 방법      
       
  생성자 설정 (기초 데이터)      
  <constructor-arg value = "">의 형태로 기초 데이터 생성      
      
  생성자 설정 (객체 데이터)      
  <list> <value> 수영 </value> </list>로 객체 데이터 생성       
      
  setter() 설정 (property)      
  <property name = " "> <value> 내용 </value> <property>로 설정      
      
  xml파일에서 namespace라는 것을 사용할 수 있는데,     
  이는 bean 설정 위에 네임 스페이스를 사용한다고 기술 후     
  지정한 문자열 : 이름으로 사용한다.  
  c = construct, p : property를 나타냄    
       
  config파일이 여러개 일때의 경우 String config ~ ; 으로 기술한 뒤       
  AbstractApplicationContext ctx = new GenericXmlApplicationContext(~,~);     
  으로 스프링 컨테이너에서 ","로 구분하여 사용한다.         
       
* JAVA를 이용한 DI 설정방법    
  @ Configuration으로 '이 클래스는 스프링 설정에 사용되는 클래스'라고 명시해준다.     
  @ bean 객체를 생성한다.      
  생성자에 설정       
  프로퍼티에 설정 한다.    
      
* XML과 JAVA를 같이 사용     
  2개중 하나의 방법을 선택해야 함.      
  1. XML파일 안에 JAVA파일을 포함시켜 사용하는 방법      
  2. JAVA파일에 XML파일을 포함시켜 사용하는 방법
      
