## 단일 책임 원칙(SRP)
- SRP 요약: 객체에는 하나의 책임만 정의함으로써 특정 객체의 책임에 대한 변경이 다른 객체의 책임에 끼치는 영향을 최소화한다.
- SRP 구현: Spring MVC 주요 컴포넌트(Controller, Service)는 HTTP 요청 메소드에 따라 각각 구현되어 있다. 
예를 들어, '한우 상품'에 대한 '목록 조회 요청'을 처리하는 책임은 KoreanBeefListController 객체에 유일하게 존재하는 list 메소드로 구현되어 있다.  
- 참고: [Product UML](https://github.com/MJbae/The-Perfect-OOP/wiki/UML#product-uml)

## 개방 폐쇄 원칙(OCP)
- OCP 요약: 추상 객체 기반의 서비스 구조를 재사용하면서 기존 기능에 대한 변경사항 없이 기능의 확장이 가능하다. 기능의 확장에 대한 생산 비용이 최소화된다.
- OCP 구현: Chicken에 대한 상품 추가 시 Product 기반의 추상 객체를 재사용하면서 기존 Korean Beef나 YLD Pork에 대한 변경을 고려할 필요가 없다.
- 참고: [Product UML](https://github.com/MJbae/The-Perfect-OOP/wiki/UML#product-uml)

## 리스코프 대체 원칙(LSP)
- LSP 요약: 인터페이스와 추상 클래스를 타입으로 하는 기본 구조에서 구현체만을 변경하여 기존 구조를 활용할 수 있다.
- LSP 구현: '고객' 생성에 대한 HTTP 요청을 처리하는 컨트롤러에서 UserCreateService 인터페이스 타입을 대상으로 Service 컴포넌트에 대한 의존성을 주입 받고 있다.
- 참고: [CustomerCreateController.java](https://github.com/MJbae/The-Perfect-OOP/blob/main/src/main/java/mj/oop/controller/CustomerListController.java)

## 인터페이스 분리 원칙(ISP)
- ISP 요약: 하나의 큰 인터페이스 보다는 작은 인터페이스를 복수개로 생성한다. 기능의 확장 시 작은 인터페이스의 결합으로 구현하는 것이 예상치 못한 확장에 낮은 유지보수 비용으로 대응할 수 있다. 
- ISP 구현: 'Product', 'User'에 대한 SpringMVC의 주요 컴포넌트는 모두 하나의 책임을 정의한 인터페이스로 정의되어 있다.
- 참고: [Product UML](https://github.com/MJbae/The-Perfect-OOP/wiki/UML#product-uml), [User UML](https://github.com/MJbae/The-Perfect-OOP/wiki/UML#user-uml)

## 의존성 역전 원칙(DIP)
- DIP 요약: 추상 객체에 의존하여 구현체가 유연하게 결합한다. 추상 객체 기반으로 결합되면 필요 시 전체 구조에서 필요한 부분에만 구현체를 바꿀 수 있기 때문에 유지보수 비용이 적게 든다.
- DIP 구현: 'Product', 'User'에 대한 SpringMVC의 주요 컴포넌트는 모두 추상 클래스나 인터페이스로 정의되어 서로 결합되어 있다.
- 참고: [Product UML](https://github.com/MJbae/The-Perfect-OOP/wiki/UML#product-uml), [User UML](https://github.com/MJbae/The-Perfect-OOP/wiki/UML#user-uml)