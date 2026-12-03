- 작성자: 양사무엘
- 작성일: 2026-12-03

# Control Rotation

PlayerController내부에 있는 값이다.

빙의된 폰과 폰의 컴포넌트들은 이 값을 읽어서 특정 기능을 작동시킨다.

| 누가        | 언제                  | 어떻게    |
| ----------- | --------------------- | ----- |
| 폰 몸통    | PC가 회전을 갱신할 때 | PC가 폰의 FaceRotation을 호출해 줌. 폰은 bUseControllerRotationYaw 등이 켜진 축만 적용   |
| SpringArm  | 매 Tick               | bUsePawnControlRotation이면 주인 폰의 시선 방향(= ControlRotation)을 읽어 팔 방향으로 씀 |
| CameraComponent      | 매 Tick               | bUsePawnControlRotation이면 같은 방식 (1인칭에서 사용)                                   |
| CharacterMovement     | 매 Tick               | bUseControllerDesiredRotation이면 그 방향으로 몸을 서서히 돌림                 |
| 내 코드                | 원할 때               | GetControlRotation() (예: InputMove의 이동 기준)      |
| AnimBP| 매 프레임 |GetBaseAimRotation()으로 조준 방향(Aim Offset)을 계산 |


|	|카메라 스위치 OFF	|카메라 스위치 ON|
|---|---|---|
|몸통 스위치 OFF	|마우스를 움직여도 화면 변화 없음 (값만 바뀌고 아무도 안 씀)	|카메라만 궤도 회전, 몸은 따로 (+ CMC Orient = 3인칭 액션)|
|몸통 스위치 ON	|몸이 돌고, 카메라는 등 뒤에 붙어서 같이 돎	|몸과 카메라가 함께 마우스를 따라감 (3인칭 슈터)|