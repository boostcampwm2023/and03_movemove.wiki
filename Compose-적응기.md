# 입문

- K034 K039 캠퍼와 미리 기술 상의후 `Compose` 를 사용하기로 하였습니다! 
- 두분과는 다르게 `Compose` 를 완전 처음 접해보는 입장이어서 미리 최대한 학습 하기로 생각하였습니다.
- K034 캠퍼에게 페어 프로그래밍으로 지도 받으며 아래와 같은 페이지를 구성해보았습니다. <br>
<p align="center">
<img src="https://github.com/boostcampwm2023/and03_movemove/assets/55921031/c9ad893f-73c3-4828-a933-8e06e228ff9d" alt="image" width="300" height="500">
</p>

- 현재는 K039 캠퍼의 조언에 따라 Developer 의 Basics Codelab을 수강하고 있습니다. 
<p align="center">
<img src="https://github.com/boostcampwm2023/and03_movemove/assets/55921031/dd07c051-06a8-4ea9-93ef-ec5c5c5bbc50" alt="image" width="300" height="500">
</p>

## Devloper Basics Codelab 
- https://developer.android.com/codelabs/jetpack-compose-basics#0
- Codelab 에서 State Hoisting과 lazycolumn, remember에 대한 기초 개념을 학습하였습니다.

```
@Composable
fun Greeting(name: String) {
    var expanded by remember { mutableStateOf(false) }
    val extraPadding by animateDpAsState(
        targetValue = if (expanded) 48.dp else 0.dp,
        label = "",
        animationSpec = tween(durationMillis = 2000)
    )
    Surface(
        color = MaterialTheme.colorScheme.primary,
        modifier = Modifier.padding(horizontal = 8.dp, vertical = 4.dp)
    ) {
        Row(modifier = Modifier.padding(24.dp)) {
            Column(
                modifier = Modifier
                    .weight(1f)
                    .padding(bottom = extraPadding)
            ) {
                Text(text = "Hello,")
                Text(text = "$name!")
            }
            OutlinedButton(onClick = { expanded = !expanded }) {
                Text(
                    text = if (expanded) "Show less" else "Show more",
                    color = Color.White
                )
            }
        }
    }
}
```
- expanded가 갱신되면 Greeting 함수가 Recomposition이 되고 expnaded 값에 맞게 extraPadding이 갱신됩니다.
- 갱신된 변수들이 뷰 변경 로직에 관여합니다. (Column의 padding + Text의 text)
- by 키워드로 expanded.value가 아닌 expanded로 사용할 수 있습니다.

``` 
@Composable
fun MyApp() {
    var shouldShowOnboarding by rememberSaveable { mutableStateOf(true) }
    if (shouldShowOnboarding) {
        OnboardingScreen(onContinueClicked = { shouldShowOnboarding = false })
    } else {
        Greetings()
    }
}

@Composable
fun OnboardingScreen(onContinueClicked: () -> Unit) {

    Column(
        modifier = Modifier.fillMaxSize(),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text("Welcome to the Basics Codelab!")
        Button(
            modifier = Modifier.padding(vertical = 24.dp),
            onClick = onContinueClicked
        ) {
            Text("Continue")
        }
    }
}

```
- 고차함수 형식으로 MyApp 에서 상태를 변경하는 함수를 OnboardingScreen함수에 넘깁니다.
- 위와 같은 방식을 State Hoisting으로 학습하였습니다.
