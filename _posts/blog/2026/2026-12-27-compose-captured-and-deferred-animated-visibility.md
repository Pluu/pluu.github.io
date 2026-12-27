---
layout: post
title: "[메모] Compose CapturedAnimatedVisibility와 DeferredAnimatedVisibility 정리"
date: 2026-12-27 23:28:00 +09:00
tag: [Android, AndroidX, Compose]
categories:
- blog
- Android
---

Compose Animation **1.13.0**(2026년 11월 18일 릴리즈)에서 `CapturedAnimatedVisibility`가 새로 추가되고, `DeferredAnimatedVisibility`가 Stable로 승격되었다.

두 API는 모두 기존 AnimatedVisibility를 보완하지만, 해결하려는 문제가 서로 다르다.

<!--more-->

------

> 본 글은 Gemini를 사용하여 초안을 작성한 후 검수하였습니다.

## 버전 정보

- 라이브러리 : androidx.compose.animation:animation:1.13.0 (2026년 11월 18일 릴리즈)
- 주요 변경
  - [CapturedAnimatedVisibility](https://developer.android.com/reference/kotlin/androidx/compose/animation/CapturedAnimatedVisibility.composable) 신규 추가
  - [DeferredAnimatedVisibility](https://developer.android.com/reference/kotlin/androidx/compose/animation/DeferredAnimatedVisibility.composable) 및 Deferred Transition 관련 API Stable 승격

## 1. CapturedAnimatedVisibility

`CapturedAnimatedVisibility`는 숨김(exit) 전환이 시작되는 순간 자식 Composition을 즉시 제거하고, 마지막으로 그린 프레임을 GraphicsLayer로 캡처해 exit 애니메이션을 수행한다.

{% include youtube.html id="soNz9vojFUI" %}

### 핵심 동작

- Exit 중 Composition 즉시 제거 : visible 값이 false가 되면 자식 트리를 바로 해제하고 정적 스냅샷 레이어로 exit 전환만 수행
- 데이터·리소스 즉시 해제 : 닫기 직후 데이터를 null로 비우거나 상태를 바로 정리해도 exit 중 크래시나 빈 화면 방지
- 터치 및 내부 애니메이션 차단 : 정적 캡처 레이어이므로 exit 중 제스처에 반응하지 않으며 내부 무한·공유 요소 애니메이션 중단
- AnimatedVisibilityScope 미제공 : exit 중 콘텐츠가 살아 있지 않아 content 람다에 스코프를 전달하지 않음

### 시그니처

`Boolean` 직접 전달 방식과 `MutableTransitionState<Boolean>` 전달 방식 두 가지 오버로드를 제공한다.

```kotlin
@Composable
fun CapturedAnimatedVisibility(
    visible: Boolean,
    modifier: Modifier = Modifier,
    enter: EnterTransition = fadeIn() + expandIn(),
    exit: ExitTransition = shrinkOut() + fadeOut(),
    label: String = "CapturedAnimatedVisibility",
    content: @Composable () -> Unit,
)

@Composable
fun CapturedAnimatedVisibility(
    visibleState: MutableTransitionState<Boolean>,
    modifier: Modifier = Modifier,
    enter: EnterTransition = fadeIn() + expandIn(),
    exit: ExitTransition = shrinkOut() + fadeOut(),
    label: String = "CapturedAnimatedVisibility",
    content: @Composable () -> Unit,
)
```

### 샘플 코드

콘텐츠가 사라질 때 자식 Composition을 즉시 제거하므로, 닫기와 동시에 리소스 정리가 필요한 UI에 그대로 적용할 수 있다.

```kotlin
import androidx.compose.animation.CapturedAnimatedVisibility
import androidx.compose.animation.expandVertically
import androidx.compose.animation.fadeIn
import androidx.compose.animation.fadeOut
import androidx.compose.animation.shrinkVertically
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.unit.dp

@Composable
fun CapturedAnimatedVisibilitySample() {
    var visible by remember { mutableStateOf(true) }

    Column {
        Button(onClick = { visible = !visible }) {
            Text(if (visible) "Hide" else "Show")
        }
        Spacer(Modifier.height(16.dp))
        CapturedAnimatedVisibility(
            visible = visible,
            enter = fadeIn() + expandVertically(),
            exit = fadeOut() + shrinkVertically(),
        ) {
            // visible이 false가 되는 순간 자식 Composition 즉시 제거
            Box(
                modifier = Modifier
                    .size(100.dp)
                    .background(Color.Blue, shape = RoundedCornerShape(8.dp))
            )
        }
    }
}
```

> 출처 : [CapturedAnimatedVisibility - Android Developers](https://developer.android.com/reference/kotlin/androidx/compose/animation/CapturedAnimatedVisibility.composable)

## 2. DeferredAnimatedVisibility

`DeferredAnimatedVisibility`는 Predictive Back 같은 제스처 연동 2단계 전환을 처리하기 위한 확장 함수다. [DeferredTransitionState](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/DeferredTransitionState)와 rememberDeferredTransition으로 생성한 DeferredTransition 위에서만 호출한다.

{% include youtube.html id="VXJlcTj8fD0" %}

### 핵심 동작

- 2단계 전환 제어
  - Phase 1 (Deferred) : `DeferredTransitionState.defer(targetState)` 호출로 시작하며, `mutableTransform` 블록에서 scale·offset·alpha·veil을 제스처 진행률에 맞춰 수동 업데이트
  - Phase 2 (Handoff) : `DeferredTransitionState.animateTo(targetState)` 호출로 종료하며, 수동으로 적용된 변환값을 enter/exit 전환으로 연결
- Deferred 단계의 EnterExitState 유지 : entering 콘텐츠는 PreEnter, exiting 콘텐츠는 Visible 상태 유지
- Exiting 핸드오프 정책 ("sustain unless specified")
  - exit 전환에 명시한 속성(예: fadeOut) : 마지막 수동 값에서 목표값으로 애니메이션
  - exit 전환에 생략한 속성(예: slideOut) : 전환이 끝날 때까지 마지막 수동 값 유지

### 시그니처

```kotlin
@Composable
fun <T : Any?> DeferredTransition<T>.DeferredAnimatedVisibility(
    visible: (T) -> Boolean,
    modifier: Modifier = Modifier,
    enter: EnterTransition = fadeIn() + expandIn(),
    exit: ExitTransition = shrinkOut() + fadeOut(),
    mutableTransform: MutableTransform? = null,
    content: @Composable AnimatedVisibilityScope.() -> Unit,
)
```

### 샘플 코드

실제 앱에서는 `PredictiveBackHandler` 같은 제스처 콜백이 진행 상태와 오프셋을 갱신한다.

```kotlin
import androidx.compose.animation.DeferredAnimatedVisibility
import androidx.compose.animation.MutableTransform
import androidx.compose.animation.core.DeferredTransitionState
import androidx.compose.animation.core.rememberDeferredTransition
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.size
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.unit.IntOffset
import androidx.compose.ui.unit.dp

@Composable
fun DeferredAnimatedVisibilitySample(
    visible: Boolean,
    isBackGestureInProgress: Boolean,
    swipeOffset: IntOffset,
) {
    val transitionState = remember { DeferredTransitionState(visible) }
    val transition = rememberDeferredTransition(transitionState)

    LaunchedEffect(isBackGestureInProgress, visible) {
        if (isBackGestureInProgress) {
            transitionState.defer(visible)
        } else {
            transitionState.animateTo(visible)
        }
    }

    transition.DeferredAnimatedVisibility(
        visible = { it },
        mutableTransform = MutableTransform { fullSize ->
            if (isBackGestureInProgress) {
                val progressX = (swipeOffset.x.toFloat() / fullSize.width).coerceIn(0f, 1f)
                // 스와이프 진행률에 맞춰 최대 80%까지 축소
                scale = 1f - (progressX * 0.2f)
                // 스와이프 좌표만큼 이동
                offset = swipeOffset
            }
        },
    ) {
        Box(
            modifier = Modifier
                .size(200.dp)
                .background(Color.Red)
        )
    }
}
```

> 출처 : [DeferredAnimatedVisibility - Android Developers](https://developer.android.com/reference/kotlin/androidx/compose/animation/DeferredAnimatedVisibility.composable)

## 3. 한눈에 비교 및 선택 기준

{% include img_assets.html id="/blog/2026/1227/visibility-api-comparison.png" %}

- AnimatedVisibility : exit 중에도 공유 요소 전환이나 내부 애니메이션을 이어가야 하는 일반 UI
- CapturedAnimatedVisibility : 화면을 닫을 때 데이터를 즉시 null로 비우거나 무거운 리소스를 바로 해제해야 하는 UI
- DeferredAnimatedVisibility : Predictive Back처럼 제스처 진행률에 따라 속성을 수동 제어한 뒤 자동 전환으로 넘겨야 하는 UI

## 참고

- [AndroidX Compose Animation Release Notes](https://developer.android.com/jetpack/androidx/releases/compose-animation)
- [CapturedAnimatedVisibility API Reference](https://developer.android.com/reference/kotlin/androidx/compose/animation/CapturedAnimatedVisibility.composable)
- [DeferredAnimatedVisibility API Reference](https://developer.android.com/reference/kotlin/androidx/compose/animation/DeferredAnimatedVisibility.composable)
- [DeferredTransitionState API Reference](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/DeferredTransitionState)
