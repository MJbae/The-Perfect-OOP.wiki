- SRP 요약: 모든 객체는 하나의 책임을 정의함으로써 특정 객체의 책임에 대한 변경이 다른 객체의 책임에 대한 영향을 최소화한다.
- SRP 구현: Spring MVC 주요 컴포넌트(Controller, Service)는 HTTP 요청 메소드에 따라 각각 구현되어 있다. 
예를 들어, '한우 상품'에 대한 '목록 조회 요청'을 처리하는 책임은 KoreanBeefListController 객체에 유일하게 존재하는 list 메소드로 구현되어 있다.  
- 참고: [Product UML](https://github.com/MJbae/The-Perfect-OOP/wiki/UML#product-uml)