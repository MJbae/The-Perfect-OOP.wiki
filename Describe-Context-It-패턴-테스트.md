## Describe-Context-It 패턴 선택 이유
- 객체지향 패러다임에 따라 객체의 역할을 중심으로 테스트 구조를 유지하고 보강하는데 비용이 낮음
- 세 가지 계층 구조에 따라 작성된 각각의 테스트 케이스가 완성된 문장을 만듬으로써 전체적인 테스트 구조를 이해하는데 편리함
- 특정 객체의 책임에 대해 테스트 케이스가 보강될 필요가 있다면, 계층 구조 안에 명시된 의존성을 보고 기존 테스트 코드의 의존관계를 빠르게 파악하여 추가적인 테스트 코드를 작성할 수 있음

## Reference
- better specs / https://www.betterspecs.org/
- 기계인간 John Grip / https://johngrib.github.io/wiki/junit5-nested/#describe---context---it-%ED%8C%A8%ED%84%B4