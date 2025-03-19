setValue(Any, forKey: String) firebase ... 기타 DB 작업 등에서 String으로 프로퍼티에 접근해야 하는 경우가 왕왕 있다. 

그럼 프로퍼티가 추가될때마다 Constant를 추가해야 되는건가? -> 에구 귀찮다... 실수하기도 딱 좋다! 

그래서 새로운 방식으로 편의 기능을 만들어보면 어떨까 싶었다. 

물론 Decodable을 채택한 다음, json 파일을 통해 property의 이름에 접근하는 방법도 있지만, 프로퍼티 이름에 접근할 때마다 Decoding을 해줘야 한다는 단점이 있다. 

우선 대충 setValue 에 필요한건 속성의 이름, 타입, 값 이렇게 세가지 정도겠다. 

그럼 각각의 정보를 어떻게 알 수 있을까? 

## Mirror

첫번째로 속성의 이름을 알기 위해서 쓰는 친구다. 

> substructure과 display style을 표현한다.
> 

재밌게도 Mirror를 쓰면 private 속성에도 접근할 수 있는 방법이 있다. 하지만, 안 쓰는 게 당근 좋다. 

[[[iOS - swift] private 프로퍼티 접근하는 방법 (#Mirror, private var, private let 프로퍼티 접근)](https://ios-development.tistory.com/1523)](https://ios-development.tistory.com/1523)

열거형인지, 구조체인지 판단도 가능하다. pointcofree에서는 이 기능으로 재밌는 친구를 만들기도 했다. 

## Keypath

 Keypath를 통해 접근할 수 있는 방법이 있다. 

`Keypath<RootType, PropertyType>` 가 기본적인 문법이다. 

예시를 들면 

```swift
struct Member {
    let name: String
    let age: Int
}

let member = Member(name: "허거덩", age: 10)
let keypath: Keypath<Member, String> = \.name
member[keyPath: \Member.name] // 허거덩 
member[keyPath: \.age] // 10 
```

## @dynamicMemberLookUp

동적 멤버 접근이라는 친구인데, 많이 사용하지 않는 친구이지만 런타임에 어떤 이름의 멤버가 존재하는지 판단하는 용도로 사용할 수 있다. 

예시를 들면 아래와 같이 사용해볼 수 있다. 

```swift
@dynamicMemberLookup
struct Book {

	subscript(dynamicMember member: String) -> String {
		return member
	}
}

let book: Book = .init() 
book.우와 // 우와 
book.흠 // 흠 
```

보통 딕셔너리와 조합이 괜찮기도 하고 많이 사용한다. 아래처럼 활용할 수 있다. 

```swift
@dynamicMemberLookup

struct Cache {
	private var map: [String: String] = ["우와" : "wowa"]
	subscript(dynamicMember member: String) -> String {
		return map[member]!
	}
}

let book: Book = .init() 
book.우와 // "wowa"
```

예전에는 member로 접근할 수 있는 타입이 String으로 한정되었는데 (Swift 4) 

최근부터 Keypath를 통한 접근이 가능해졌다고 한다. (Swift 5.1) 

이 포스트에서 목적 달성은 못했는데, 사실 이 친구를 도입하고 싶었던 이유도 Keypath를 통한 접근이 가능해졌기 때문이었다. 

결과 코드는 아래와 같다. 

```swift
@dynamicMemberLookup
struct Proxy<T> {
    private let wrappedValue: T
    private var mapping: [String: Property] = [:]
    var allProperties: [Property] {
        Array(mapping.values)
    }
    
    init(wrappedValue: T) {
        self.wrappedValue = wrappedValue
        Mirror(reflecting: wrappedValue).children
            .compactMap {
                guard let label = $0.label else { return nil }
                return (label, Property(name: label,
                                        type: type(of: $0.value),
                                        value: $0.value))
            }
            .forEach{ key, value in
                mapping[key] = value
            }
    }
    
    subscript(dynamicMember member: String) -> Property? {
        mapping[member]
    }
}
```

우리 프로젝트에서 Proxy를 적용한다면 다음과 같이 만들어볼 수 있다. 

```swift
let dog: Dog = Dog(name: "후추추", size: .superSmall, keyword: [.energetic])
let managedObject = NSManagedObject(entity: dogEntity, insertInto: context)
managedObject.setValue(dog.keyword.map{ $0.rawValue }, forKey: "keyword")
managedObject.setValue(dog.name, forKey: "name")
managedObject.setValue(dog.size.rawValue, forKey: "size")
```

```swift
let dogProxy: Proxy<Dog> = .init(wrappedValue: dog)
dogProxy.allProperties {
    managedObject.setValue($0.value, forKey: $0.name)
}
```

따라서 제네릭으로도 표현이 가능하다. 

```swift
let proxy: Proxy<T> = .init(wrappedValue: T.init())
proxy.allProperties {
	managedObject.setValue($0.value, forKey: $0.name)
}
```

문제가 하나 있다면 CoreData에 들어갈 수 있는 데이터 타입을 proxy와 매치시켜주어야 한다는 점이다. 

장점: 프로퍼티가 추가될 때마다 상수 추가할 필요 없음. 관리의 편의성 

단점: 런타임에 결정되기 때문에 성능상 이슈가 있을 수 있다. 

더 해볼거리

동적 Keypath 구성하기

사실 이게 의미가 있으려면 String 타입으로 dynamicMember를 구성하면 안 된다. 

동적 Keypath를 생성하고 keypath를 통해 속성에 접근할 수 있도록 만들어야 하는데, (타입 안정성 때문) 

동적 Keypath를 만드는 방법을 Swift 에서 제공하고 있지 않아서 우회 방법을 찾는 중… 좋은 아이디어 받습니다.