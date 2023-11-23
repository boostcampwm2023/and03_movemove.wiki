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

# 어떻게 해결하였는가?

위에서 언급한 이슈를 해결하기 위해 [비디오 스트리밍 최적화](https://github.com/boostcampwm2023/and03_movemove/pull/34)를 수행했습니다.

이 최적화는 3개의 ExoPlayer 인스턴스를 사전에 생성하고 재활용하는 방식으로 진행되었습니다.

3개의 ExoPlayer를 통해 이전 화면, 현재 화면, 그리고 다음 화면의 영상을 효율적으로 처리하면서 시스템 리소스를 효과적으로 활용할 수 있습니다.

동시에, VideoPlayer에서 사용자의 스크롤 동작을 실시간으로 감지하여 플레이어 동작을 동적으로 조절함으로써 사용자 경험과 전반적인 성능을 향상시켰습니다.

 이런 개선은 사용자가 화면을 스크롤할 때마다 최적화된 동작을 제공함으로써 부드러운 비디오 재생을 확보할 수 있었습니다.


``` kotlin
  val exoPlayerPair = remember {
        Triple(
            ExoPlayer.Builder(context).build(),
            ExoPlayer.Builder(context).build(),
            ExoPlayer.Builder(context).build()
        )
    }
```
- 3개의 ExoPlayer 인스턴스를 담는 Triple로, 이들은 이전 화면, 현재 화면, 다음 화면의 비디오 재생을 담당

``` kotlin

   VerticalPager(
        modifier = Modifier.fillMaxSize(),
        state = pagerState
    ) { page ->

        val exoPlayer = when (page % 3) {
            0 -> exoPlayerPair.first
            1 -> exoPlayerPair.second
            else -> exoPlayerPair.third
        }

        Box(modifier = Modifier.fillMaxSize()) {
            VideoPlayer(
                exoPlayer = exoPlayer,
                uri = videoUri[page]
            )

          ,,,
        }
```

- 내부에서 각 페이지에 대한 비디오 플레이어를 구성하고, 현재 페이지에 따라 해당하는 ExoPlayer 인스턴스를 선택하여 사용

``` kotlin

     when (pagerState.currentPage % 3) {
            0 -> {
                exoPlayerPair.first.play()
                exoPlayerPair.second.pause()
                exoPlayerPair.third.pause()
            }

            1 -> {
                exoPlayerPair.first.pause()
                exoPlayerPair.second.play()
                exoPlayerPair.third.pause()
            }

            2 -> {
                exoPlayerPair.first.pause()
                exoPlayerPair.second.pause()
                exoPlayerPair.third.play()
            }
        }

```
- 현재 페이지에 해당하는(사용자가 보고있는) ExoPlayer를 제외하고 나머지 ExoPlayer들을 모두 일시 정지


``` kotlin
   DisposableEffect(Unit) {
        onDispose {
            exoPlayerPair.first.release()
            exoPlayerPair.second.release()
            exoPlayerPair.third.release()
        }
    }

```
- 해당 화면이 사라질 때 ExoPlayer 인스턴스들을 해제

``` kotlin
    LaunchedEffect(uri) {
        val dataSourceFactory: DataSource.Factory = DefaultHttpDataSource.Factory()
        val source = HlsMediaSource.Factory(dataSourceFactory)
            .createMediaSource(MediaItem.fromUri(uri))

        exoPlayer.apply {
            setMediaSource(source)
            prepare()
            playWhenReady = true
            videoScalingMode = C.VIDEO_SCALING_MODE_SCALE_TO_FIT_WITH_CROPPING
            repeatMode = Player.REPEAT_MODE_ONE
        }
    }

```

- 비디오 URI가 변경될 때마다 호출되어 ExoPlayer에 새로운 미디어 소스를 설정하고 비디오를 로드

</details>


