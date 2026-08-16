---
title: AnimatedSwitcherTransitionBuilder
slug: AnimatedSwitcherTransitionBuilder-typedef
---

```dart
typedef AnimatedSwitcherTransitionBuilder =
    Widget Function(Widget child, Animation<double> animation)
```

用于为 [AnimatedSwitcher] 生成自定义过渡效果的构建器签名。

当 `animation` 正向运行时，`child` 应处于过渡进入的过程中。

该函数应返回一个包裹给定 `child` 的组件，也可以利用 `animation` 来驱动其过渡效果。它不能返回 null。
