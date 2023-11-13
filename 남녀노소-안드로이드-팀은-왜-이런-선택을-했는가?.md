# `Jetpack Compose` vs `Android View`

- `Jetpack Compose` 도입에 도전하고 싶은 인원이 있었음
- 여전히 `Android View` 를 사용하는 팀이 많은 것은 맞지만, `Jetpack Compose` 를 사용해 본 입장에서 충분한 생산성의 향상을 경험
    - 예시
        
        ### `Android View`
        
        ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a684a563-065e-40c1-ade2-54516bd9fda2/8aa10edd-d905-4fbf-8067-3a41d0b2aa25/Untitled.png)
        
        - `Android View` 의 경우, 간단하게 레이아웃 라운드 처리만 진행하려고 해도 별도의 파일을 추가하여야 함. 또한, 색상이 달라지는 경우에는 그만큼 파일이 더 추가되어야 함
        - `View` 재사용 시, 필요에 따라 속성 값 변경 요구됨
        
        ### `Jetpack Compose`
        
        ```jsx
        Box(modifier = Modifier.clip(shape = RoundedCornerShape(8.dp)))
        ```
        
        - UI 를 `Kotlin` 코드로 구현하기 때문에, 때에 따라 한 두 줄의 코드 변경으로 원하는 UI 를 만들 수 있어 합리적
        - `xml` 파일이 추가되지 않기 때문에 코드 작성 시 불필요한 움직임이 없음
- `Data 에 의한 상태 관리` 에 용이
    - 예시
        
        ### `Android View`
        
        ```kotlin
        binding.loadingPrgoress.visibility = if (state.isLoading) View.VISIBLE else View.GONE
        ```
        
        ### `Jetpack Compose`
        
        ```kotlin
        if (state.isLoading) LoadingProgress()
        ```
        

---

# `Clean Architecture`

- `Clean Architecture` 는 레이어를 분리하여 유연하고 테스트 가능한 프로젝트를 만들기 위함
- 모듈 분리를 통해 레이어를 나누었음 → 의존 관계 설정 용이
- 안정적인 구현
- 구조가 매우 직관적이므로, 소스 코드를 처음 보는 인력이 소스를 이해하기 용이

---

# `Hilt`

- 인스턴스를 클래스 외부에서 주입하기 위해서 인스턴스에 대한 생명주기에 대한 관리가 필요한데, 이를 자동으로 관리해주는 것이 `Android` 전용 `DI` 라이브러리 `Dagger` `Hilt`이다.
- `Hilt` 는 기존의 `Dagger` 기반으로 하여 `Dagger` 보다 러닝커브가 낮고, 초기 `DI` 환경 구축이 어렵지 않으며 `Android` 앱에 최적화 된 `DI` 라이브러리
- 또한 `Jetpack`, `AAC` 라이브러리를 통해서 `Hilt` 의존성 주입을 간편하게 구현하도록 지원하므로 여러 장점이 있다.

즉, `Koin` 이 `Kotlin` 에 특화된 심플한 `DI` 라면 `Hilt` 는 `Android` 에 특화된 `DI` 라이브러리이다.

이와 같이 `Android`를 개발하면서 `Hilt`를 안 쓸 이유가 없다.

---

# `MVI`

- `Jetpack Compose` 도입을 결정하면서, 이벤트 관리에 대한 고민 증대
    - `Jetpack Compose` 의 경우, 특성 상 코드 인덴트가 깊어지기 좋음
    - 자연스럽게 이벤트들이 코드 전체에 산개하게 됨 → 관리 어려움
    - `StateHoisting` 으로 어느 정도 해결할 수 있으나, 코드가 과하게 지저분해지는 경향 **有**
    - `MVI` 를 사용하여 이러한 문제를 직접적으로 해결
- 레이어 간 모든 통신은 `Intent` 로 이루어 짐
    - `Jetpack Compose` 는 `View` 메서드를 정의하기 용이하지 않은 구조로 되어 있음
        - 재사용 가능성이 `Jetpack Compose` 의 핵심 기능이므로, 프로젝트 내 다양한 위치에 서로 다른 `Composable` 이 다수 존재할 수 있음
    - 그러므로, `View` 는 데이터의 표현과 유저 이벤트만 수용하도록 설계되어야 함
    - UI 구현이 아닌 소스 (별도의 함수 본문)가 `Composable` 내에 작성되면 스니펫의 가독성은 향상될지 몰라도, 전체 소스에 대한 가독성은 떨어짐
    - `Intent` 를 통해 각 레이어가 소통하므로, `Intent` 에 대부분의 정보가 표현되게 되고, 이를 통해 전체 소스 코드에 대한 가독성 향상을 꾀할 수 있음

---

# `Coil`

- `Kotlin` 으로 구현된 이미지 처리 라이브러리
- `Coroutine` 사용하여 이미지 로드

### vs `Glide`

- `Coroutine` 을 사용하므로,  `BackgroundThread` 를 사용하는 `Glide` 와 다르게 `Native Code` 호출 메모리가 적음 → 성능 좋음
- `Jetpack Compose` 와 통합이 더 쉬움.
    - 예시
        
        ### `Glide`
        
        ```bash
        GlideImage(
            modifier = Modifier
                .weight(1f)
                .height(60.dp),
            model = image, // Image url
            contentDescription = "reviewImage",
            contentScale = ContentScale.Crop
        )
        ```
        
        ### `Coil`
        
        ```bash
        AsyncImage(
            modifier = Modifier
                .clip(shape = CircleShape)
                .size(24.dp),
            model = reviewComment.userImage[0], // Image url
            contentDescription = "commentAuthorImage",
            contentScale = ContentScale.FillBounds
        )
        ```
        
        일반적으로, 이미지를 그냥 불러오는 과정에서는 두 라이브러리의 코드가 비슷함.
        
        다만, `Glide` 의 경우, 단순한 이미지를 보여주는 기능을 떠나 여타 속성을 추가하려면 조금 지저분해짐
        
        ```kotlin
        GlideImage(
            modifier = Modifier.size(24.dp),
            model = author?.profilePath ?: "",
            contentDescription = "profileImage",
            requestBuilderTransform = object : RequestBuilderTransform<Drawable> {
                override fun invoke(p1: RequestBuilder<Drawable>): RequestBuilder<Drawable> {
                    return p1.thumbnail()
                }
            }
        )
        ```
        
        에러 처리 관련 코드 역시, `Coil` 이 압도적으로 깔끔함
        
        ### `Glide`
        
        ```lisp
        GlideImage(
            modifier = Modifier.size(24.dp),
            model = author?.profilePath ?: "",
            contentDescription = "profileImage",
            requestBuilderTransform = {
                it.error(ContextCompat.getDrawable(context, R.drawable.ic_image_error))
            }
        )
        ```
        
        심지어 `Glide` 는 `ContextCompat` 까지 사용해야 함
        
        ### `Coil`
        
        ```lisp
        AsyncImage(
            modifier = Modifier
                .fillMaxWidth()
                .height(120.dp),
            model = brand.imagePath?.get(0) ?: "",
            contentDescription = "brandLogoImage",
            contentScale = ContentScale.Inside,
            error = painterResource(id = R.drawable.ic_image_error)
        )
        ```
        

---

# `MediaPlayer` vs `ExoPlayer`

`MediaPlayer`와 `ExoPlayer`는 안드로이드에서 미디어 재생을 위한 두 가지 주요 라이브러리이다.

### `MediaPlayer`란?

`MediaPlayer`는 Android에서 제공되는 내장 미디어 재생 라이브러리로, 간단한 미디어 재생을 위한 사용이 간편한 특징을 갖고 있다. 주로 `HTTP`나 `RTSP`와 같은 특정 스트리밍 프로토콜을 지원하며, 기본적인 미디어 포맷에 대한 재생에 용이하다. 그러나 스트리밍 처리가 제한적이며, 고급 기능이나 커스터마이즈 옵션은 부족하다. UI 구현은 간단하나, 오디오 포커싱 및 다중 트랙과 같은 고급 오디오 처리에는 제한적이다.

### `ExoPlayer`란?

`ExoPlayer`는 Google에서 개발하고 유지보수하는 강력한 미디어 재생 라이브러리이다. 다양한 미디어 포맷과 스트리밍 프로토콜을 지원하며, 고급 기능과 커스터마이즈 옵션을 풍부하게 제공한다. `HTTP`, `DASH`, `SmoothStreaming`, `HLS` 등 다양한 스트리밍 프로토콜을 처리할 수 있으며, 동적인 네트워크 조건에서의 적응적인 스트리밍과 오류 처리, 버퍼링 관리를 자동으로 수행한다. 고급 기능들은 다중 트랙, 서브타이틀, 재생 품질 제어 등이 포함되어 있다.

### 어떤 것을 선택해야 할까?

미디어 재생에 있어서 단순한 요구사항을 충족하는 경우에는 `MediaPlayer`를 사용할 수 있지만, 스트리밍 서비스를 사용하는 경우나 더 복잡하고 고급 기능이 필요한 경우에는 `ExoPlayer`를 선택하는 것이 더 적합할 수 있다.

따라서 이번 프로젝트에서는 HLS 스트리밍 프로토콜 처리와 고급 기능을 활용하기 위해 `ExoPlayer`를 채택하였다.

---

# `JUnit` vs `Kotest`

- `JUnit` 은 주석 및 테스트 구조에 대해 기존 `Java` 구문을 따르는 반면 `Kotest` 는 `Kotlin` 의 간결하고 기능 지향적인 접근 방식을 취한다. 이로 인해 `Kotest` 에서 더 읽기 쉽고 간결한 테스트 코드로 이어질 수 있다.
- `Coroutine` 을 직접적으로 지원
- 다양한 기업에서 채택하고 있다.
- 예시 샘플 코드
    
    `Junit`
    
    ```kotlin
    @TestInstance(Lifecycle.PER_CLASS)
    class JUnit5SampleTest {
    
        @Test
        fun testExample() {
            val result = 2 + 2
    
            assertEquals(4, result, "2 + 2 should be equal to 4")
            assertTrue(result > 0, "Result should be positive")
            assertFalse(result < 0, "Result should not be negative")
            assertNotNull(result, "Result should not be null")
    
            println("Executing testExample()")
        }
    }
    ```
    
    `Kotest`
    
    ```kotlin
     class KotestSampleTest : FunSpec({
    
        // This is a test
        test("Test Example") {
            val result = 2 + 2 
    
            result shouldBe 4 
            result shouldBeGreaterThan 0 
            result shouldNotBeLessThan 0 
            result shouldNotBe null 
    
            println("Executing Test Example") 
        } 
    })
    ```