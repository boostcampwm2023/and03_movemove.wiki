
ExoPlayer를 통해 비디오 스트리밍중 백그라운드로 이동하게 되면 [ExoPlayer가 파괴되지 않는 이슈](https://github.com/boostcampwm2023/and03_movemove/issues/55)를 발견했다.

이슈를 접했을 때 바로 Activity Lifecycle을 활용할 수 있을 것으로 생각했다. 그러나 Compose에서 Lifecycle에 접근하는 방법을 잘 알지 못해 공식 문서를 참고했다. [Compose 부수 효과 공식 문서](https://developer.android.com/jetpack/compose/side-effects?hl=ko#snapshotFlow)를 보게되면 DisposableEffect를 사용하여 라이프사이클 이벤트를 감지하고 이에 대한 처리를 수행할 수 있다는 것을 알 수 있다. 위 공식 문서를 이해하면 다음과 같다.

DisposableEffect는 Composable이 처음 구성될 때 실행되며, 해당 Composable이 해제될 때 onDispose 블록 안의 작업을 수행할 수 있는 부수 효과이다. LifecycleEventObserver를 정의하여 라이프사이클 이벤트를 관찰하고, 해당 이벤트에 따라 필요한 동작을 수행할 수 있다. Composable이 해제될 때 onDispose가 실행되며, DisposableEffect가 해제될 때 수행할 작업을 정의한다.

위 공식 문서를 읽고 내 코드에 응용하면 다음과 같다.

``` kotlin

        DisposableEffect(lifecycleOwner) {
            val observer = LifecycleEventObserver { _, event ->
                if (event == Lifecycle.Event.ON_RESUME) {
                    when (pagerState.settledPage % 3) {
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
                } else if (event == Lifecycle.Event.ON_STOP) {
                    exoPlayerPair.first.pause()
                    exoPlayerPair.second.pause()
                    exoPlayerPair.third.pause()
                }
            }

            lifecycleOwner.lifecycle.addObserver(observer)

            onDispose {
                lifecycleOwner.lifecycle.removeObserver(observer)
                exoPlayerPair.first.release()
                exoPlayerPair.second.release()
                exoPlayerPair.third.release()
            }
        }


``` 

위의 코드를 보면 DisposableEffect를 사용하여 Composable의 생명주기 이벤트를 관찰하고, 해당 이벤트에 따라 ExoPlayer를 조작하는 부수 효과를 구현한 것이다.

- DisposableEffect 블록에서는 lifecycleOwner의 라이프사이클 이벤트를 감지한다.
- ON_RESUME 이벤트가 발생하면 pagerState.settledPage를 기준으로 현재 페이지를 판별하여 ExoPlayer를 제어한다.
- ON_STOP 이벤트가 발생하면 모든 ExoPlayer를 일시 정지시킨다.
- onDispose 블록에서는 라이프사이클 옵저버를 제거하고, 모든 ExoPlayer를 해제한다.
쉽게 말해, 해당 코드는 페이지가 백그라운드로 이동하게 되면 ExoPlayer를 일시 정지하고, 페이지가 다시 화면으로 나타날 때 현재 화면에 해당하는 ExoPlayer가 다시 실행한다. 페이지가 화면에서 완전히 사라질 때는 모든 ExoPlayer 자원을 해제하는 역할을 한다.

**이렇듯, 위 공식문서를 읽고 Activity Lifecycle과 DisposableEffect를 활용하여 이슈를 해결했다.**
