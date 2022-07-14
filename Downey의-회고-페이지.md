# 2022 07 11

- 생각 : 
커밋 단위 정하기가 어려웠다. 보통 자연스럽게 이정도면 최소 커밋단위겠지? 라고 생각하였다. 
[링크](https://brunch.co.kr/@doubleshot/1159) 

하지만, 논의를 진행하기 위해 자료를 찾다보니 비즈니스 피쳐를 하나의 커밋으로 하며, 기능 수정, 리팩토링, 파일 추가 등 카르마 컨벤션에 따르기도 하는 것으로 보였다. 하지만 비즈니스 피쳐 단위는 브랜치로 작성하여 merge하면, revert할 때 덩어리로 취소 할 수 있으므로 비즈니스 피쳐 단위는 의미가 없다는 생각이 들었다.
결론적으로, 하나의 기능을 커밋한다. 이 때, 기능은 객체의 정의와, 그 동작으로 정의한다. 로 팀내에서 정하였다.

- 할 일 : 
멘토에게 프로젝트와 이슈관리에 대한 질문.

# 2022 07 12

- 오늘의 고민 : 
  - VC.loadView()에서 keyboardView.init(frame: self.view.frame)의 코드를 사용한다.
  - 이 때, ![image](https://user-images.githubusercontent.com/68788135/178475383-c0059eba-41e1-45c8-9a50-2dd9496ef8a0.png) 의 정보에 따르자면, loadView() 이후로 updateConstraints()가 적용된다. 그렇게 때문에 self.view.bound가 존재하는데 의문이 있음.


- 멘토의 추천 : 
  - 많은 것을 보여주는 것도 방향이지만, 기본에 충실한 방향도 좋다.

# 2022 07 13
- 더 알아볼 점. :
  - UIControl.State.rawValue는 2진수방식으로 증가한다.-> 0 1 2 4 8 
  - 하지만 shiftKey의 action 실행 후 , 각 키의 action을 실행 했을 때, sender.state의 rawValue는 5였다. 이를 통해 구현된 하드코딩으로 구현되었으므로, 수정 할 필요가 있다.

- 오늘 한 일 : keyboardView 레이아웃,,,,

# 2022 07 14

- 오늘의 고민 : 
  - UIControl.State
     - UInt로 되어있어, 32bit의 flag를 control하는 UIControl.State는 .init(rawValue: Int)로 instancing할 수 있다. 이 때, rawValue는 State의 bitFlag를 Int화 한 것이다.
     - 그러므로 만약 State.rawValue == 0 이면 .normal, == 1이면 highlight이다.
     - isSelected == true, isHighlighted == true 일 때 rawValue == 5 이다.
     - 이와 같은 type을 Swift는 `OptionSet` 이라 정의한다.
     - State는 isSelected와 같은 변수를 통해 조절 할 수 있다. 하지만 State자체를 변경 할 수는 없다. get-Only이다.

  - UIControl.State.Application
     - 이는 selected와 같은 UIControl.state중 하나이다.
     - 이를 이용하여 shift가 눌려져 있을때에, application state로 변환하여 키보드의 title을 변경하려 하였으나, 이는 state변경 방법의 부재로 실패하였다.

- 여담 : UIControl.Event 또한 `OptionSet`인 것 같다. 흘긋 봄! 근데 확실히는 안봄!
- 진행 한 일 : 
  - UIControl에 대한 공부
  - 키보드 레이아웃 재조정. 모든 iPhone device에 대응되는 것으로 보임.

