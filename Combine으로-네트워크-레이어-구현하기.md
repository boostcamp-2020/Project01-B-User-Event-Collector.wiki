# Combine으로 네트워크 레이어 구현하기

## 간단한 GET 요청을 위한 객체 만들기

### 1. 네트워크 통신을 담당할 객체 구현

   ```swift
   final class NetworkService {
       private let session: URLSession
       
       init(session: URLSession = .shared) {
           self.session = session
       }
   }
   ```

   네트워크 통신에 활용할 URLSession 프로퍼티를 선언.

   URLSession.shared 외에 커스텀 URLSession을 사용해야 할 상황을 위해 생성 시점에 주입받도록 구현하고 기본값으로 .shared를 설정해줌

   > tip: [언제 커스텀 URLSession을 사용하나요?](https://github.com/boostcamp-2020/Project01-B-User-Event-Collector/wiki/Combine%EC%9C%BC%EB%A1%9C-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%EB%A0%88%EC%9D%B4%EC%96%B4-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0#%EC%96%B8%EC%A0%9C-%EC%BB%A4%EC%8A%A4%ED%85%80-urlsession%EC%9D%84-%EC%82%AC%EC%9A%A9%ED%95%98%EB%82%98%EC%9A%94)

### 2. 네트워크 통신 중 발생하는 에러 구분을 위한 커스텀 에러타입 선언

   ```swift
   enum NetworkError: Error {
       case invalidURL                       // 잘못된 URL
       case unsuccessfulResponse             // HTTPStatusCode가 200번대가 아닐 때
       case unknownError(message: String)    // 알수없는 에러 발생
   }
   ```

### 3. 네트워크 요청을 위한 메서드 만들기

   ```swift
   final class NetworkService {
       
       ...
       
       func request(url: String) -> AnyPublisher<Data, NetworkError> {
           
       }
   }
   ```

   Output으로 Data, Failure로 NetworkError를 방출하는 Publisher를 반환함

### 4. 인자로 받은 url 문자열을 URL 타입으로 변환

   ```swift
   func request(url: String) -> AnyPublisher<Data, NetworkError> {
       guard let url = URL(string: url) else {
           return Fail(error: NetworkError.invaildURL).eraseToAnyPublisher()
       }
   }
   ```

   인자로 받은 url의 형식이 잘못되어 URL이 생성되지 않았을 때 [Fail](https://developer.apple.com/documentation/combine/fail) Publisher를 통해 invaildURL 에러 방출

   메서드 반환값을 AnyPublisher로 맞춰주기 위해 [eraseToAnyPublisher()](https://developer.apple.com/documentation/combine/just/erasetoanypublisher()) 로 Fail Publisher의 타입을 추상화

### 5. 변환한 url을 URLSession의 [dataTaskPublisher(for:)](https://developer.apple.com/documentation/foundation/urlsession/3329708-datataskpublisher)의 인자로 전달

   ```swift
   func request(url: String) -> AnyPublisher<Data, NetworkError> {
       guard let url = URL(string: url) else {
           return Fail(error: NetworkError.invaildURL).eraseToAnyPublisher()
       }
       return session.dataTaskPublisher(for: url)
   }
   ```

### 6. [tryMap](https://developer.apple.com/documentation/combine/publishers/merge/trymap(_:))을 활용해 dataTaskPublisher가 방출하는 Output (Data, URLResponse)에서 URLResponse의 StatueCode를 구분해 예외처리를 하고, Data만 반환

   ```swift
   func request(url: String) -> AnyPublisher<Data, NetworkError> {
       guard let url = URL(string: url) else {
           return Fail(error: NetworkError.invaildURL).eraseToAnyPublisher()
       }
       return session.dataTaskPublisher(for: url)
           .tryMap { (data, response) -> Data in
               guard let response = response as? HTTPURLResponse,
                     (200..<300).contains(response.statusCode) else {
                   throw NetworkError.unsuccessfulResponse
               }
               return data
           }
   }
   ```

   URLResponse는 StatusCode로 예외처리를 하는 것 외엔 필요없기 때문에 Data만 반환해줌

### 7. [mapError](https://developer.apple.com/documentation/combine/future/maperror(_:))를 활용해 구분할 수 없는 에러를 NetworkError로 매핑

   ```swift
   func request(url: String) -> AnyPublisher<Data, NetworkError> {
       guard let url = URL(string: url) else {
           return Fail(error: NetworkError.invaildURL).eraseToAnyPublisher()
       }
       return session.dataTaskPublisher(for: url)
           .tryMap { (data, response) -> Data in
               guard let response = response as? HTTPURLResponse,
                     (200..<300).contains(response.statusCode) else {
                   throw NetworkError.unsuccessfulResponse
               }
               return data
           }
           .mapError { error -> NetworkError in
               if let error = error as? NetworkError {
                   return error
               }
               return NetworkError.unknownError(message: error.localizedDescription)
           }
           .eraseToAnyPublisher()
   }
   ```

   앞선 Fail Publisher와 마찬가지로 타입을 메서드 반환값인 AnyPublisher로 맞춰주기 위해 eraseToAnyPublisher()를 활용해 추상화

### 사용 예시

```swift
final class Example {
    private let networkService = NetworkService()
    private var cancellables: Set<AnyCancellable> = []
    
    func example() {
        networkService.request(url: "www.google.com")
            .sink { result in
                switch result {
                case .finished:
                // 정상적으로 Publisher의 값 방출이 종료되었을 때
                case let .failure(error):
                // 에러가 발생으로 Publisher의 값 방출이 정상적으로 종료되지 않았을 때
                }
            } receiveValue: { data in
                // 네트워크 통신을 통해 받아온 Data 활용
            }
            .store(in: &cancellables)
    }
}
```

<br>
<br>
<br>
<br>
<br>
<br>

----


### 언제 커스텀 URLSession을 사용하나요?

- URLSession.shared의 한계

  - 서버에서 데이터가 도착하는대로 데이터를 점진적으로 얻을 수 없음 

    (데이터를 한번에 받아오는 게 아닌 차근차근 받아오는 것을 할 수 없음)

  - 세부적인 기본 동작을 커스터마이징 할 수 없음

  - 인증을 수행할 수 있는 기능이 제한되어있음

  - 앱이 실행되고 있지 않을 때 백그라운드에서 다운로드나 업로드를 수행할 수 없음

- shared의 한계 때문에 직접 URLSession을 생성해야 할 땐 URLSession의 configuration을 지정해줘야 함

  | Configuration                    | 설명 |
  | --------                  | -------- |
  | [default](https://developer.apple.com/documentation/foundation/urlsessionconfiguration/1411560-default)                | shared와 유사하게 동작하지만 커스터마이징이 가능, Delegate를 활용해 데이터를 점진적으로 가져올 수도 있음   |
  | [ephemeral](https://developer.apple.com/documentation/foundation/urlsessionconfiguration/1410529-ephemeral) | default와 유사하지만 캐시, 쿠키, 자격증명을 디스크에 기록하지 않음   |
  | [background](https://developer.apple.com/documentation/foundation/urlsessionconfiguration/1407496-background)   | 앱이 실행되지 않는 동안에도 백그라운드에서 다운로드나 업로드를 수행할 수 있음     |