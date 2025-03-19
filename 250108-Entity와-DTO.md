### DTO → Entity

(추상적인, raw한 타입에서 구체적인 타입으로)

- DTO에서 computed 프로퍼티로 Entity를 리턴하는 방식

### Entity → DTO

(구체적인 타입에서 더 큰 타입으로)

- DTO를 생성하는 파라미터로 Entity를 받는 이니셜라이저를 만들어서 하려 했음

다른 타입(DTO-Entity 변환하는)을 따로 만들어 활용하는 것은 어떨지?

Mapper