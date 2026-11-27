- 작성자: 양사무엘
- 작성일: 2026-11-18

# Delegate란?
발행 구독 패턴에서 중개인 역할을 하는 것이 Delegate이다.

## 발행 구독 패턴
발행자와 구독자, 그 사이에 중개인이 있는 패턴

발행자는 중개인에게 컨텐츠가 생산되었음을 알린다. 중개인은 구독자에게 컨텐츠가 생상되었음을 알린다. 발행자와 구독자는 서로를 몰라도 중개인을 통해 컨텐츠를 생산하고 소비할 수 있다.

### 장단점
발행자와 구독자는 서로 영향을 끼치지 않는다. 유지보수가 쉽다는 뜻이지만 서로 반대 쪽의 상황을 알 수가 없다.

## 언리얼 델리게이트 선언 방법
*언리얼 델리게이트 선언 매크로*
```Cpp
DECLARE_{델리게이트 유형}_DELEGATE_{바인드 될 함수 명세}
```

### 델리게이트 유형
전달 방식과 프로그래밍 언어에 따라 델리게이트 유형이 결정된다.

1. 발행자와 구독자가 1:1로 주고 받는지 Vs. 발행자와 구독자가 1:N으로 주고 받는지
2. C++로만 사용할 것인지 Vs. C++과 블루프린트에서 사용할 것인지

|||
|---|---|
|C++ / 1:1 | DECLARE_DELEGATE|
|C++ / 1:N | DECLARE_MULTICAST_DELEGATE|
|C++ and Blueprint / 1:1 | DECLARE_DYNAMIC_DELEGATE|
|C++ and Blueprint / 1:N | DECLARE_DYNAMIC_MULTICAST_DELEGATE|

### 바인드 될 함수 명세
반환값과 매개변수를 DELEGATE 옆에 `RetVal`과 `{개수}Param(s)`를 붙여서 표현

|||
|---|---|
|매개변수 없음, 반환값 없음 | DECLARE_DELEGATE|
|매개변수 1개, 반환값 없음 | DECLARE_DELEGATE_OneParam |
|매개변수 3개, 반환값 있음 | DECLARE_DELEGATE_RetVal_ThreeParams|

### 구독 방법
|||
|---|---|
|Bind- | 1:1 델리게이트|
|Add- | 1:N 델리게이트|
|AddDynamic() | 1:N 다이나믹 델리게이트에 바인드|
|AddUObject() | 1:N 델리게이트에 멤버함수 바인드|
|AddUFunction() | 1:N 델리게이트에 UFUNCTION 멤버함수 바인드|

### 알림 함수
1:1 델리게이트 : Execute() \
1:N 델리게이트 : Broadcast()