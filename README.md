# ☁️ ClimbCloud

고양이가 구름을 밟고 위로 올라가 꼭대기 깃발에 닿는 2D 점프 게임입니다. Unity 2D 수업 실습으로 만들었습니다.

<p>
  <img src="Assets/Resource/cat.png" height="80" alt="고양이">
  <img src="Assets/Resource/cat_jump2.png" height="80" alt="점프하는 고양이">
  <img src="Assets/Resource/cloud.png" height="56" alt="구름">
  <img src="Assets/Resource/flag.png" height="80" alt="깃발">
</p>

| | |
|---|---|
| **종류** | 대학 수업 실습 (Unity 2D) |
| **올린 때** | 2025.9 |
| **도구** | Unity 2021.3 LTS, C# |

## 조작

- `←` `→`: 좌우로 걷기
- `Space`: 점프
- 꼭대기 깃발에 닿으면 판이 끝납니다

## 구현한 것

| 스크립트 | 하는 일 |
|---|---|
| [`PlayerController.cs`](Assets/Scripts/PlayerController.cs) | `Rigidbody2D`에 힘을 줘서 걷고 점프함. 최고 걷기 속도를 제한하고, 가는 방향에 맞춰 그림을 좌우로 뒤집고, 걷는 속도에 맞춰 걷기 애니메이션 빠르기(`Animator.speed`)를 바꿈. 깃발에 닿으면(`OnTriggerEnter2D`) 장면을 바꿈 |
| [`CameraController.cs`](Assets/Scripts/CameraController.cs) | 카메라가 고양이 높이를 따라 위로 올라감 (가로 위치는 고정) |
| [`ClearDirector.cs`](Assets/Scripts/ClearDirector.cs) | 클리어 화면에서 화면을 누르면 게임을 다시 시작함 |

장면은 게임 화면 `GameSence`와 클리어 화면 `ClearScene`, 두 개입니다.

## 알아 둘 것

- 깃발에 닿으면 클리어 화면으로 넘어가도록 만들려 했지만, `PlayerController.cs`가 게임 장면(`GameSence`)을 다시 불러와서 지금은 처음부터 다시 시작합니다. 그 줄의 장면 이름을 `ClearScene`으로 바꾸면 클리어 화면이 나옵니다.
- 빌드 설정의 첫 장면이 비어 있는 `SampleScene`이라, 에디터에서는 `Assets/GameSence.unity`를 열고 실행합니다.

## 실행

1. Unity Hub에서 Unity 2021.3.38f1로 이 폴더를 엽니다.
2. `Assets/GameSence.unity`를 열고 Play를 누릅니다.
