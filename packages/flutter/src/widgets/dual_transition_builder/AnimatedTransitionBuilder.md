---
title: AnimatedTransitionBuilder
slug: AnimatedTransitionBuilder-typedef
---

```dart
typedef AnimatedTransitionBuilder =
    Widget Function(
      BuildContext context,
      Animation<double> animation,
      Widget? child,
    )
```

[DualTransitionBuilder] 所使用的构建器回调。

该构建器应返回一个由所提供的 `animation` 驱动、并包裹所提供 `child` 的过渡效果。

传给该构建器的 `animation` 总是从 0.0 正向运行到 1.0。

可选的 `child` 组件表示一个不依赖动画取值的预构建组件子树。

在此处传入一个预构建组件并将其纳入返回的组件树，可以避免在动画的每一帧都重新构建它，在某些情况下能显著提升性能。
