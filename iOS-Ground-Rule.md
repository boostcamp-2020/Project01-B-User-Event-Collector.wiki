# iOS Ground Rule

### struct, class, extension
- 첫 시작부분에 한줄씩 줄바꿈한다.
```swift
class ClassExample {

    let number: Int
}

struct StructExample {

    let number: Int
}

extension StructExample {

    func function() { 
    
    }
}
```
- 상속받지 않는 클래스는 final을 붙여 명시한다
```swift
final class Example { }
```

### IBOutlet / IBAction
- IBOutlet : object의 full name을 붙여준다
```swift
@IBOutlet weak var saveButton!
@IBOutlet weak var titleLabel!
@IBOutlet weak var contentTextView!

```
- IBAction : [outlet 명칭][행동]
  인자로 받아오는 sender의 클래스는 구체타입으로 명시한다
```swift
@IBAction func saveButtonTouched(_ sender: UIButton) {

}
```

### 프로퍼티 선언 순서

- IBOutlet
- 연산 프로퍼티

### 프로퍼티 타입 선언
- 프로퍼티를 선언할 때 타입을 생략할 수 있다면 생략한다.

### 함수의 길이가 길어지면 인자를 구분하여 줄바꿈한다

### self 명시
- self는 꼭 필요할 때만 명시하고 나머지는 생략한다.

### 타입 추론
- 값을 할당할 때 타입 추론이 가능할 땐 생략한다
```swift
view.backgroundColor = .red
```

### Swift Lint 적용

### 명시되어있지 않은 부분은 [Raywenderlich Style Guide](https://github.com/raywenderlich/swift-style-guide) 참고