# 동기
저희 남녀노소 안드로이드 팀은 서버로부터 받아 온 영상을 재생하기 위해 `ExoPlayer` 를 사용하고 있습니다.

이유는 스트리밍 형식 (`.m3u8`) 파일에 대한 처리가 간편하기 때문인데요.

다만, 이를 재생하는 `PlayerView` 는 `Jetpack Compose` 와 통합이 안 되어서, `AndroidView` 라는 `Composable` 을 통해 UI 를 구성하여야 합니다.

이 과정에서, `VerticalPager` 와 `ExoPlayer` 및 `PlayerView` 를 함께 사용하게 되었고, 남녀노소 안드로이드 팀은 곧 **최적화** 에 대한 고민을 시작했습니다.

![image](https://github.com/boostcampwm2023/and03_movemove/assets/82919343/b9cacd36-91e9-4fe1-ba3d-5b8cb79a4444)
![image](https://github.com/boostcampwm2023/and03_movemove/assets/82919343/acc6d7ab-ce04-477d-b756-f0f750d630e2)

---
# 이슈는 무엇인가?
* `ExoPlayer` 및 `AndroidView` 는 `Recomposition` 에 대해 안전한가?

  * 만약 그렇다면, `DisposableEffect { }` 의 `key` 인자로 넘기지 않아도 되는 것이 아닌가?

* `ExoPlayer` 는 매 페이지마다 서로 다른 주소값을 가지는 별개의 객체로 생성되는가?

  * 만약 그렇다면, 매 페이지마다 새로운 객체를 생성하지 않을 방법은 없는가?

위와 같은 이슈를 해결하기 위한 논의가 있었고, 이는 다음과 같습니다.

![image](https://github.com/boostcampwm2023/and03_movemove/assets/82919343/a3c9ede1-a0a6-4291-be58-eff415d08e2c)

`ExoPlayer` 와 `PlayerView` 를 `Activity` 나 `Fragment` 의 프로퍼티로 보유하고 있도록 구현할 수 있다면 참 좋았겠습니다.

`by Lazy` 를 통해 생성을 늦춰 **할 수 있는 최대한의 최적화**를 해볼 수 있었을테니까요. 다만 저희는 `Screen-Level-Composable` 로 구현하고 있으므로,

이와 같은 해결법을 실행하기 위해서는 `remember` 를 활용하여야 했습니다.

작성중..

