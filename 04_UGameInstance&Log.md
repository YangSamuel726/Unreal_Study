- 작성자: 양사무엘
- 작성일: 2026-11-16

# UGameInstance

UObject 클래스를 상속 받는 UGameInstance 클래스이다.

GameInstance 객체는 프로젝트 세팅에서 '맵 & 모드'에서 설정할 수 있으며 게임 실행 중에 단 하나만 존재하는 객체이다.

Init()함수와 Shutdown()함수는 게임의 시작과 실행시 호출되며 override함수를 통하여 재정의 할 수 있다. 이 경우 Super(부모)의 함수를 호출하여 언리얼 엔진의 기본 동작을 실행시켜주어야 안전하다.

Super::Init(), Super::Shutdown (C#의 base와 같은 느낌이다.)

# IsValid()

오브젝트가 유효한지를 반환해주는 함수로 Pending Kill, GC가 수거하기 전 상태를 포함하여 검사를 해주기에 단순 nullptr 검사보다 안전하다.

# Log

언리얼에도 다양한 로그를 찍는 방법이 있다.

### UE_LOG(카테고리, 로그수준, TEXT())

언리얼 엔진의 출력 로그에 메시지를 출력시켜주는 매크로이다.

### check

false인 경우 게임이 크래시 나도록 하는 매크로이다.

false시 내가 정한 메시지를 띄워주는 checkf도 있다.

### ensure

false인 경우 게임이 크래시 나지는 않지만 메시지 로그에 텍스트를 출력해준다.

ensureMsgf는 false시 메시지 로그에 내가 정한 텍스트를 추가로 출력해 준다.
