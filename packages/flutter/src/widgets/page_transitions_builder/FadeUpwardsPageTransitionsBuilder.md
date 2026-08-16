---
title: FadeUpwardsPageTransitionsBuilder
slug: FadeUpwardsPageTransitionsBuilder-class
---

一个页面过渡构建器，通过淡入并向上滑动的方式，为进入的页面添加动画效果。

此过渡效果结合了两种动画：

- 使用缓入（ease-in）曲线的淡入效果
- 从屏幕顶部下方 25% 处开始的向上滑动效果

最终形成的动画会呈现出流畅的进入效果：新页面在逐渐显现的同时，看起来像是从下方升起。

另请参阅：

- [OpenUpwardsPageTransitionsBuilder]，定义了一种与 Android P 提供的页面过渡效果类似的过渡效果。
- [ZoomPageTransitionsBuilder]，定义了默认的页面过渡效果，与 Android Q 中提供的效果类似。
- [CupertinoPageTransitionsBuilder]，定义了一种与原生 iOS 页面过渡效果相匹配的水平过渡效果。
- [PredictiveBackPageTransitionsBuilder]，定义了一种在 Android U 及更高版本上允许窥视当前路由背后内容的页面过渡效果。

## 构造函数

### new

```dart
const FadeUpwardsPageTransitionsBuilder()
```

构造一个使页面向上滑动的页面过渡动画。
