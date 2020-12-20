# Combine

- **비동기 이벤트 처리**에 도움을 주는 프레임워크
- **시간의 흐름**에 따라 여러 종류의 비동기 이벤트를 처리하기 위한 **선언적 Swift API** 제공
- 이벤트 처리 코드를 **중앙 집중화**하고, 기존의 Target/Action, Notification, KVO 등의 **여러 비동기 이벤트 처리 방법들을 Combine으로 통일**함으로써 유지보수가 용이하고 가독성이 좋은 코드를 작성할 수 있음

## Publishers

- Output과 Failure타입을 정의
- 시간의 흐름에 따라 한개 이상의 Subscriber 인스턴스에 Output, Failure를 전달
- 연결된 Subscriber의 Input, Failure는 Publisher의 Output, Failure와 타입이 일치해야함
- Publisher에 Subscriber를 연결하는 subscribe(_:)

```swift
protocol Publisher {
  associatedtype Output
  associatedtype Failure: Error
  
  func subscribe<S: Subscriber>(_ subscriber: S)
	  where S.Input == Output, S.Failure == Failure
}
```

## Subscribers

- Publisher로 부터 값을 받으면 동작
- 연결된 Publisher의 Output, Failure 타입을 자동으로 일치시키는 [sink](https://developer.apple.com/documentation/combine/publisher/sink(receivecompletion:receivevalue:)), [assign](https://developer.apple.com/documentation/combine/publisher/assign(to:on:)) 제공
- Subscriber에게 Publisher를 성공적으로 subscribe 했음을 Subscription을 통해 알리는 receive(subscription:)
  - 이 메서드를 통해 Subscriber에게 Subscription 인스턴스를 제공, Subscriber는 이를 활용해 Publisher에게 값을 요청하고, subscribe를 취소할 수 있음
- Publisher가 값을 방출했음을 알리는 receive(_:)
- Publisher가 값 방출을 정상적으로 완료했거나 오류가 발생하여 종료되었음을 알리는 receive(completion:)

```swift
protocol Subscriber {
  associatedtype Input
  associatedtype Failure: Error
  
  func receive(subscription: Subscription)
  func receive(_ input: Input) -> Subscribers.Demand
  func receive(completion: Subscribers.Completion<Failure>) 
}
```



![스크린샷 2020-12-20 오후 10 43 23](https://user-images.githubusercontent.com/50410213/102715000-c0072500-4315-11eb-8654-930d1cc87c86.png)


## Operators

- Publisher 프로토콜을 채택한 구조체 형태로 제공
- Publisher를 subscribe (upstream)
- Publisher로 부터 받은 값을 가공, 가공한 결과를 방출하는 Publisher를 반환
- 반환된 Publisher를 통해 Subscriber에게 값 전송 (downstream)
- 여러가지 작업을 하는 Operator들을 제공

![스크린샷 2020-12-20 오후 10 50 03](https://user-images.githubusercontent.com/50410213/102714997-bb427100-4315-11eb-87e7-46ad4337cd15.png)



## Reference

- https://developer.apple.com/documentation/combine
- https://developer.apple.com/videos/play/wwdc2019/722/
- https://developer.apple.com/documentation/combine/publisher
- https://developer.apple.com/documentation/combine/subscriber