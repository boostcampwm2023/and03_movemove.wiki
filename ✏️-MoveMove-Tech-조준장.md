> 조준장 기술 블로그


<details>
    <summary>MediaPlayer와 ExoPlayer를 비교해보자!</summary>

# MediaPlayer와 ExoPlayer를 비교해보자!

MediaPlayer와 ExoPlayer는 안드로이드에서 미디어 재생을 위한 두 가지 주요 라이브러리이다.

### MediaPlayer란?

`MediaPlayer`는 Android에서 제공되는 내장 미디어 재생 라이브러리로, 간단한 미디어 재생을 위한 사용이 간편한 특징을 갖고 있다. 주로 HTTP나 RTSP와 같은 특정 스트리밍 프로토콜을 지원하며, 기본적인 미디어 포맷에 대한 재생에 용이하다. 그러나 스트리밍 처리가 제한적이며, 고급 기능이나 커스터마이즈 옵션은 부족하다. UI 구현은 간단하나, 오디오 포커싱 및 다중 트랙과 같은 고급 오디오 처리에는 제한적이다.

### ExoPlayer란?

`ExoPlayer`는 Google에서 개발하고 유지보수하는 강력한 미디어 재생 라이브러리이다. 다양한 미디어 포맷과 스트리밍 프로토콜을 지원하며, 고급 기능과 커스터마이즈 옵션을 풍부하게 제공한다. HTTP, DASH, SmoothStreaming, HLS 등 다양한 스트리밍 프로토콜을 처리할 수 있으며, 동적인 네트워크 조건에서의 적응적인 스트리밍과 오류 처리, 버퍼링 관리를 자동으로 수행한다. 고급 기능들은 다중 트랙, 서브타이틀, 재생 품질 제어 등이 포함되어 있다.

### 어떤 것을 선택해야 할까?

미디어 재생에 있어서 단순한 요구사항을 충족하는 경우에는 `MediaPlayer`를 사용할 수 있지만, 스트리밍 서비스를 사용하는 경우나 더 복잡하고 고급 기능이 필요한 경우에는 `ExoPlayer`를 선택하는 것이 더 적합할 수 있다.


따라서 이번 프로젝트에서는 HLS 스트리밍 프로토콜 처리와 고급 기능을 활용하기 위해 `ExoPlayer`를 채택하였다.


</details>

<details>
    <summary>비디오 스트리밍을 최적화 해보자!</summary>


# 비디오 스트리밍을 최적화 해보자!

서버로부터 받아 온 영상을 재생하기 위해 `ExoPlayer` 를 사용하고 있다.

이유는 스트리밍 형식 (`.m3u8`) 파일에 대한 처리가 간편하기 때문이다.

다만, 이를 재생하는 `PlayerView` 는 `Jetpack Compose` 와 통합이 안 되어서, `AndroidView` 라는 `Composable` 을 통해 UI 를 구성하여야 한다.

이 과정에서, `VerticalPager` 와 `ExoPlayer` 및 `PlayerView` 를 함께 사용하게 되었고, 곧 **최적화** 에 대한 고민을 시작했다.

![image](https://github.com/boostcampwm2023/and03_movemove/assets/82919343/b9cacd36-91e9-4fe1-ba3d-5b8cb79a4444)
![image](https://github.com/boostcampwm2023/and03_movemove/assets/82919343/acc6d7ab-ce04-477d-b756-f0f750d630e2)

---
## 이슈는 무엇인가?
* `ExoPlayer` 및 `AndroidView` 는 `Recomposition` 에 대해 안전한가?

* 만약 그렇다면, `DisposableEffect { }` 의 `key` 인자로 넘기지 않아도 되는 것이 아닌가?

* `ExoPlayer` 는 매 페이지마다 서로 다른 주소값을 가지는 별개의 객체로 생성되는가?

* 만약 그렇다면, 매 페이지마다 새로운 객체를 생성하지 않을 방법은 없는가?


## ExoPlayer를 하나만 생성하고 재구성하는 방식
### 장점
- 메모리 사용량이 감소하고 성능이 향상될 수 있다.
- ExoPlayer를 생성하고 초기화하는 비용이 줄어들어 스무스한 스크롤링이 가능하다.
### 단점
- ExoPlayer의 상태를 재설정해야 하므로 스크롤 중에 영상이 재생 중일 때 일시 정지되거나 재시작될 수 있다.
- 영상 간 전환 시 초기화 과정에서 로딩 시간이 발생할 수 있다.

## 각각의 영상에 대해 새로운 ExoPlayer를 생성하는 방식
### 장점
- 각 영상에 대해 별도의 ExoPlayer를 사용하므로 독립적인 재생이 가능하다. 스크롤 중에 다른 영상으로 이동해도 해당 영상은 중단되지 않는다.
- 영상 간 전환 시 초기화에 따른 로딩 시간이 없다.
### 단점
- 메모리 사용량이 증가할 수 있다. 
- 여러 개의 ExoPlayer 인스턴스를 유지하기 때문에 메모리 소비가 높아질 수 있다.

## 결론적으로..

메모리 사용량을 최소화하고자 한다면 하나의 ExoPlayer를 재사용하는 방식이 유리할 수 있다.

사용자가 스크롤 중에 영상 전환이 자주 발생하거나 사용자 경험에 민감한 경우, 각각의 영상에 대해 새로운 ExoPlayer를 생성하는 방식이 더 적합할 수 있다.

## 3개의 ExoPlayer

위에서 언급한 두 가지 핵심 이점을 동시에 얻기 위해 [비디오 스트리밍 최적화](https://github.com/boostcampwm2023/and03_movemove/pull/34)를 수행했다. 이 최적화는 3개의 ExoPlayer 인스턴스를 사전에 생성하고 재활용하는 방식으로 진행되었다. 3개의 ExoPlayer를 통해 이전 화면, 현재 화면, 그리고 다음 화면의 영상을 효율적으로 처리하면서 시스템 리소스를 효과적으로 활용할 수 있었다.

동시에, VideoPlayer에서 사용자의 스크롤 동작을 실시간으로 감지하여 플레이어 동작을 동적으로 조절함으로써 사용자 경험과 전반적인 성능을 향상시켰다. 이런 개선은 사용자가 화면을 스크롤할 때마다 최적화된 동작을 제공함으로써 부드러운 비디오 재생을 확보할 수 있었다.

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

## 하나의 ExoPlayer에서 여러개의 영상이 동시 실행되는 이슈

테스트 도중 하나의 ExoPlayer에서 여러개의 영상이 동시에 실행되는 이슈를 발견했다.

이유는 다음과 같았다. LaunchedEffect에서 uri가 변경될 때마다 새로운 미디어 소스를 설정하고 ExoPlayer 정보를 초기화하는 부분에서 초기화가 이루어지지 않아, 비디오 정보가 중첩되고 겹치는 문제가 발생한 것이었다.


위 이슈를 해결하기 위해 [LaunchedEffect를 DisposeableEffect로 바꾸면서 해결했다.](https://github.com/boostcampwm2023/and03_movemove/pull/187)

LaunchedEffect가 아닌 DisposableEffect를 도입하여, 컴포넌트가 처음 구성될 때 또는 uri가 변경될 때마다 새로운 미디어 소스를 설정하고 ExoPlayer를 초기화하도록 구현했다. 또한, DisposableEffect가 해제될 때 onDispose 블록에서 정의한 ExoPlayer를 종료하고 미디어 소스를 지우도록 했다.


``` kotlin
   DisposableEffect(uri) {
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

        onDispose {
            exoPlayer.stop()
            exoPlayer.clearMediaItems()
        }
    }
```
- DisposableEffect를 사용하여 ExoPlayer를 초기화하고 미디어를 재생


## 결과적으로 다음과 같이 최적화를 할 수 있었습니다.

<img width="40%" src="https://github.com/boostcampwm2023/and03_movemove/assets/69571848/00ab7326-d498-4bfd-91c3-43f7d50346b5">      <img width="40%" src="https://github.com/boostcampwm2023/and03_movemove/assets/69571848/ffda7a67-5c7a-4904-9fb2-1b655b45c44d">

왼쪽 : 비디오만큼 엑소플레이 생성하며 비디오 스트리밍 / 오른쪽: 3개의 엑소플레이어를 재활용하여 비디오 스트리밍

안드로이드 스튜디오 Profiler를 통해 개선 전과 후를 비교했습니다.위 그림과 같이 3개의 ExoPlayer를 재활용하여 비디오 스트리밍 하는 것이 CPU 사용량을 최적화하고 메모리 소비를 줄이며 전력 소모를 감소시킨다는 것을 확인할 수 있었습니다. 

CPU 사용량을 평균 42%에서 18%로 감소시켜 전체적으로 57% 개선되었습니다.





</details>


<details>
    <summary>MVI를 뿌셔보자!</summary>


# MVI를 뿌셔보자!


</details>

<details>
    <summary>ExoPlayer life cycle를 관리해보자!</summary>


# ExoPlayer life cycle를 관리해보자!



</details>
<details>
    <summary>Activity와 Composable로 UI를 구성해보자!</summary>


# Activity와 Composable로 UI를 구성해보자!

우리는 싱글 액티비티를 통해 여러개의 Screen으로 UI를 구성하려고 했다.


</details>

