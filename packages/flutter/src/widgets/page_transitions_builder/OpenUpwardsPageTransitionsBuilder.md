---
title: OpenUpwardsPageTransitionsBuilder
slug: OpenUpwardsPageTransitionsBuilder-class
---

一个页面过渡构建器，通过自下而上、带裁剪效果的方式，为进入的页面添加动画效果。

此过渡效果结合了多种动画：

- 从下到上逐渐显现新页面的裁剪动画
- 新页面的细微向上滑动（平移 5%）
- 旧页面的轻微向上移动（平移 2.5%）
- 背景变暗的遮罩（scrim）效果

最终形成的动画会呈现出一种层叠效果：新页面看起来像是从屏幕底部向上展开，同时上一个页面则略微向后滑动。

另请参阅：

- [FadeUpwardsPageTransitionsBuilder]，定义了一种与 Android O 提供的页面过渡效果类似的过渡效果。
- [ZoomPageTransitionsBuilder]，定义了默认的页面过渡效果，与 Android Q 中提供的效果类似。
- [CupertinoPageTransitionsBuilder]，定义了一种与原生 iOS 页面过渡效果相匹配的水平过渡效果。
- [PredictiveBackPageTransitionsBuilder]，定义了一种在 Android 上允许窥视当前路由背后内容的页面过渡效果。
- [FadeForwardsPageTransitionsBuilder]，定义了一种与 Android U 提供的页面过渡效果类似的过渡效果。

## 构造函数

### new

```dart
const OpenUpwardsPageTransitionsBuilder()
```

构造一个与 Android P 上所使用的过渡效果相匹配的页面过渡动画。
