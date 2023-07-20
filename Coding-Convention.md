# MVC 아키텍처 룰
1. `ViewController`의 복잡성 문제를 줄이기 위해 UI요소를 작성하는 모든 코드는 `View`에 위치시킵니다.
2. 사용자로부터 받는 이벤트는 `UIView`클래스 익스텐션에 `parentViewController`계산속성을 추가한 뒤, 커스텀 델리게이트 패턴으로 연결하는 방식을 채택합니다.
3. 델리게이트 연결은 `UIView` 라이프사이클 함수 내에 위치시킵니다. 
4. 델리게이트 내의 모든 이벤트처리 함수는 **프로토콜 내에 정의합니다.** 해당 프로토콜 타입으로 델리게이트 저장속성을 추가하여 관리합니다. 
5. 뷰와 뷰컨트롤러 사이의 순환참조를 방지하기 위해 델리게이트 저장속성은 `weak` 약한참조로 선언합니다. 
6. 라이프사이클 함수 내에서 뷰 컨트롤러와 델리게이트를 연결지어줍니다. 

```swift
// View
class MyView: UIView{
    weak var myViewDelegate: MyViewDelegate?

    let 버튼: UIButton = {
        let button = UIButton()
        return button
    }()

    @objc func (){
        myViewDelegate?.handleTouchUpInside()
    }

    // MARK: - LifeCycles
    override init(frame: CGRect) {
        super.init(frame: frame)
    }
    
    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }

    override func didMoveToSuperview() {
        setDelegate()
    }
    
    // 뷰컨트롤러와 델리게이트 연결
    func setDelegate(){
        loginDelegate = self.parentViewController as! LoginViewController
    }
}

protocol MyViewDelegate{
    func handleTouchUpInside()
    // ... MyView에 추가되는 나머지 이벤트핸들링 리스트
}
```

```swift
// Controller
class MyViewController: UIViewController{
    // ...
}

extension MyViewController: MyViewDelegate{
     func handleTouchUpInside(){
          print("HI")
     }
}
```

1. `viewDidLoad`와 같은 라이프사이클 내에서 뷰 컨트롤러의 `view` 속성을 커스텀뷰 클래스 인스턴스로 교체합니다.
2. 뷰컨트롤러에서 뷰의 이벤트처리 프로토콜을 채택하여 함수를 구현합니다.


## Reference
1. [Medium - iOS Development and the Wrong Kind of MVC](https://medium.com/@jimmymandersson/ios-development-and-the-wrong-kind-of-mvc-4e3e2decb82e)