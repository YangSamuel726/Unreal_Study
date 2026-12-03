- 작성자: 양사무엘
- 작성일: 2026-11-27

# Enhanced Input System

### 기존 입력 시스템 vs Enhanced Input System
기존 입력 시스템은 입력 관련 설정을 해둔 뒤에 게임 로직에서 입력 값을 처리한다. 이런 방식은 게임 플레이 중에 플레이어의 키세팅 변경에 대응할 수 없다.

그래서 Enhanced Input System은 입력 관련 설정을 플레이 중에도 변경 할 수 있게끔 해준다.

### Enhanced Input System의 동작
사용자의 입력 데이터를 최종 함수에 매핑하는 과정을 체계적으로 구성

입력을 처리하는 주체는 액션. 입력과 액션이 연결된다.

액션에서 들어온 입력을 어떻게 재가공(Modifier)할지, 어떻게 입력 이벤트를 활성화(Trigger)할지의 설정을 진행한다.

## 입력 흐름
언리얼의 입력 흐름은 복잡하다. 그러나 최소한으로 알아야 하는 흐름이 있다면 다음과 같다.

    입력 - PlayerController - 액터

우선 입력은 여러 과정을 거쳐 PlayerController에 들어온다. 여기서 PlayerController는 Subsystem이 IMC를 가지고 만든 입력매핑표를 이용해 입력을 가공한다. 이후 입력스택 순서대로 입력을 사용하기 시작한다.

액터든 폰이든 입력 스택에 포함되어야 입력을 받을 수 있다. 일반 액터는 EnableInput(PC)로 포함되고, 폰은 빙의될 때 InputComponent가 생성되어 포함된다. EnableInput한 액터는 기본적으로 폰보다 스택 위에 있어 먼저 입력을 받는다.

빙의는 컨트롤러와 폰 사이의 1:1 관계다. 폰은 SetupPlayerInputComponent에서 IA와 함수를 바인딩하고, 컨트롤러는 입력 스택을 위에서부터 돌며 해당 IA가 바인딩된 함수를 호출해 준다.

IMC를 등록하는 것은 어떤 키가 어떤 우선순위로 어떤 IA의 값이 될지 정보를 주는 것이다. 서브시스템은 켜진 IMC들을 합쳐 하나의 매핑표로 만들고, PlayerController(의 PlayerInput)는 매 프레임 이 표로 키를 IA 값으로 바꾼다.

IMC1이 a, s키를 사용하는 우선순위가 높은 애고 IMC2가 s, d키를 사용하는 우선순위가 낮은 애라고 하면. 둘다 활성화 되어 있을 경우 매핑표에는 IMC1(a, s), IMC2(d)가 남게된다.

### IMC 등록
보통 폰에서 IMC를 등록한다 하면 `NotifyControllerChanged()`에서 하는 것이 권장된다. 네트워크 환경의 경우 입력을 로컬에서 받아야 하는데 `PossessedBy()`함수는 서버에서 실행되기 때문이다. Notify함수는 로컬에서도 실행되어진다.

### Binding
폰 내부에서 Binding을 하면 기본적으로 폰에 있는 InputComponent에 바인딩 정보가 있어서 플레이어 컨트롤러가 입력스택에 있는 InputComponent를 돌면서 확인할 때 조건에 맞는 것이 있다면 입력을 준다.

`SetupPlayerInputComponent()`는 빙의할 때마다 한 번 호출된다. 빙의시에 InputComponent가 초기화되고 빙의가 해제되면 InputComponent가 제거되는데 InputComponent가 초기화 될 때 저 함수가 호출되기 때문이다. 보통 바인딩을 이 함수에서 한다. 이 함수는 서버가 아닌 로컬에서만 실행된다.