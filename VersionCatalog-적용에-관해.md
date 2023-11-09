# VersionCatalog
`VersionCatalog` 는 의존성 선언 시 선택할 수 있는 방법 중 하나입니다.

---

### 기존 방식의 문제점
우리에게 친근한 기존의 방식은 단일 모듈 프로젝트 생성 시 사용이 간편합니다. 별도로 파일을 추가할 필요 없이, 생성되는 모듈 수준의 `build.gradle` 에 필요한 의존성을 추가하면 됩니다.

그러나, 프로젝트의 사이즈가 커지는 경우, 자연스럽게 모듈화에 대한 고민이 생기게 되고, 다중 모듈로 프로젝트가 구성되면 각 모듈에 대한 의존성 관리에 신경 써야 합니다. 이 때, 기존의 방식을 사용하는 것에는 여러 문제점이 있으며, 보통 다음과 같습니다.

- 서로 다른 모듈에 동일한 의존성을 추가하고자 할 때, 버전을 다르게 작성할 수 있음
- 필요한 종속성 추가를 누락할 수 있음

### `VersionCatalog` 사용이 주는 이점
`VersionCatalog` 는 기존 방식의 문제점을 해결합니다. 의존성을 그룹핑하는 개념의 `bundle` 로 묶어 이를 프로젝트 수준에서 각 모듈의 `build.gradle` 에 제공할 수 있습니다. `VersionCatalog` 가 달성하고자 하는 것은 의존성 데이터의 중앙 집중화이며, 개발자는 안드로이드 스튜디오의 지원을 활용해 `Type-Safety` 가 보장된 방식으로 이를 참조할 수 있습니다.

---
# 대략적인 사용 방법
`libs.versions.toml` 파일의 `versions` 및 `libraries`, `plugins` 섹션에 각 종속 항목을 추가합니다. 프로젝트를 동기화하고 각 모듈의 `build.gradle` 내 선언을 `VersionCatalog` 방식으로 수정합니다.

```
[versions]
activityCompose = "1.8.0"
kotlin = "1.12.0"
kotlin-lang = "1.9.20"
androidGradlePlugin = "8.1.1"
coreKtx = "1.9.0"
appcompat = "1.6.1"
lifecycleRuntimeKtx = "2.6.2"
material = "1.10.0"

[libraries]
activity-compose = { module = "androidx.activity:activity-compose", version.ref = "activityCompose" }
androidGradlePlugin = { group = "com.android", name = "application", version.ref = "androidGradlePlugin" }
coreKtx = { module = "androidx.core:core-ktx", version.ref = "kotlin" }
lifecycle-runtime-ktx = { module = "androidx.lifecycle:lifecycle-runtime-ktx", version.ref = "lifecycleRuntimeKtx" }
material = { module = "com.google.android.material:material", version.ref = "material" }
lifecycleExtensions = { module = "com.google.android.material:material", version.ref = "material" }
lifecycleRuntime = { module = "androidx.lifecycle:lifecycle-extensions", version.ref = "material" }
junit_espresso = { module = "androidx.test.espresso:espresso-core", version = "3.5.1" }

[bundles]
common = ["coreKtx"]

[plugins]
android-application = { id = "com.android.application", version.ref = "androidGradlePlugin" }
android-library = { id = "com.android.library", version.ref = "androidGradlePlugin" }
kotlin-lang = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin-lang" }
kotlin-kapt = { id = "org.jetbrains.kotlin.kapt", version.ref = "kotlin" }
kotlin-parcelize = { id = "org.jetbrains.kotlin.plugin.parcelize", version.ref = "kotlin" }
```

실제 저희 프로젝트에 적용한 `libs.versions.toml` 파일입니다. 최초 적용이어서 최적인지는 좀 더 확인해보아야 하므로, 그대로 사용하는 것은 크게 추천드리지 않습니다.

더욱 자세한 설명은 공식 문서를 참조해주세요.

[버전 카탈로그로 빌드 이전  |  Android 스튜디오  |  Android Developers](https://developer.android.com/build/migrate-to-catalogs)

---

# 그래서, 얼마나 좋아졌는가?﻿

```
dependencies {
    implementation(project(":domain"))
    implementation(project(":data"))

    implementation(libs.bundles.common)

    // compose
    implementation(platform("androidx.compose:compose-bom:2023.03.00"))
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.ui:ui-graphics")
    implementation("androidx.compose.ui:ui-tooling-preview")
    implementation("androidx.compose.material3:material3")
    debugImplementation("androidx.compose.ui:ui-tooling")
    implementation(libs.lifecycle.runtime.ktx)

    // compose test
    androidTestImplementation(platform("androidx.compose:compose-bom:2023.03.00"))
    debugImplementation("androidx.compose.ui:ui-test-manifest")
    implementation(libs.activity.compose)

    // test
    implementation(libs.junit.espresso)

}
```

`libs.bundles.common` 에 현재는 `androidx.core:core-ktx` 뿐이긴 합니다. (아마 `Kotest` 등의 단위테스트 라이브러리가 추가되면 변동될 것 같습니다.) `bundles` 에 더 많은 라이브러리가 추가되면 더욱 편리해집니다.

위 코드는 `presentation` 모듈이라 UI 관련 라이브러리가 추가로 필요합니다. `Jetpack Compose` 의 추가로 인해, 기존의 `build.gradle` 과 큰 차이는 없어보이지만, `Hilt` 등의 전 모듈 적용 대상인 추가 라이브러리가 구성될 때마다 `VersionCatalog` 적용의 효과를 피부로 느낄 수 있을 것 같습니다.

가장 좋은 점은 `Domain` 레이어의 변화인데요.

```
dependencies {
    implementation(libs.bundles.common)
}
```

`common` Bundle 의 경우, `Hilt` 와 `Kotest` 가 추가될 예정입니다. 즉, `Hilt` 와 `Kotest` 에 대한 의존성이 `VersionCatalog` 에 추가되어도 `Domain` 모듈의 `build.gradle` 에는 어떠한 변화도 발생하지 않습니다.

---
꽤 오래 전부터 `멀티 모듈 프로젝트의 경우에는 VersionCatalog 를 적용하는 것이 심신에 이롭다` 는 이야기를 들어왔는데, 이번 기회에 적용해 볼 수 있어 좋았습니다. 아마 프로젝트가 차차 진행되면서 `VersionCatalog` 의 효험을 체험할 수 있을 것 같아요.