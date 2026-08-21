---
title: FadeForwardsPageTransitionsBuilder
slug: FadeForwardsPageTransitionsBuilder-class
---

[PageTransitionsTheme] 用它定义一种水平方向的 [MaterialPageRoute] 页面过渡动画，效果类似 Android U 上使用的默认页面过渡。

<callout-box>

此示例展示了 Android 上的默认页面过渡效果。

{@macro material_ui.dartpad_guide}

{@example /example/lib/page_transitions_theme/page_transitions_theme.3.dart#body}

</callout-box>

另请参阅：

- [FadeUpwardsPageTransitionsBuilder]，定义了一种类似 Android O 提供的页面过渡效果。
- [OpenUpwardsPageTransitionsBuilder]，定义了一种类似 Android P 提供的页面过渡效果。
- [ZoomPageTransitionsBuilder]，定义了类似 Android Q 提供效果的默认页面过渡。
- [CupertinoPageTransitionsBuilder]，定义了一种与原生 iOS 页面过渡效果一致的水平页面过渡。
- [PredictiveBackPageTransitionsBuilder]，定义了一种页面过渡效果，允许在 Android 上预览当前路由背后的内容。
- [FadeForwardsPageTransitionsBuilder]，定义了一种类似 Android U 提供的页面过渡效果。

## 构造函数

### new

```dart
const FadeForwardsPageTransitionsBuilder({Color? backgroundColor})
```

构造一个与 Android U 上使用的过渡效果相匹配的页面过渡动画。

## 静态属性

### kTransitionMilliseconds

[transitionDuration] 的值，单位为毫秒。

该值是在运行 Android 16 的物理 Pixel 9 设备上目测估算得出的。它与原生 Android 实际使用的值（800ms）并不一致，因为原生 Android 使用的是 Material 3 Expressive 弹簧效果，而 Flutter 目前尚不支持该效果。因此，至少目前而言，这只是一个近似值。

## 实例属性

### backgroundColor

两个路由之间过渡期间的背景颜色。

当新页面淡入、旧页面淡出时，此背景颜色有助于避免两个页面之间出现黑色背景。

默认为 [ColorScheme.surface]
