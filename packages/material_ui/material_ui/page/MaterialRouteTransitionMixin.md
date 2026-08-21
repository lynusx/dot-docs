---
title: MaterialRouteTransitionMixin
slug: MaterialRouteTransitionMixin-mixin
---

一个混入（mixin），为 [PageRoute] 提供与平台相适应的过渡效果。

{@template material_ui.materialRouteTransitionMixin}
在 Android 上，页面的进场过渡效果为放大并淡入，而退场页面则缩小并淡出。退场过渡效果类似，但方向相反。

在 iOS 上，页面从右侧滑入，退场时则反向滑出。当另一个页面进入并覆盖当前页面时，当前页面还会以视差效果向左偏移。（在从右到左阅读方向的环境中，这些方向会相反。）
{@endtemplate}

另请参阅：

- [PageTransitionsTheme]，定义 [MaterialRouteTransitionMixin.buildTransitions] 所使用的默认页面过渡效果。
- [ZoomPageTransitionsBuilder]，[PageTransitionsTheme] 所使用的默认页面过渡效果。
- [CupertinoPageTransitionsBuilder]，iOS 和 macOS 上的默认页面过渡效果。

## 实例方法

### buildContent

```dart
Widget buildContent(BuildContext context)
```

构建路由的主要内容。
