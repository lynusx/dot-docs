---
title: RestorableRouteBuilder
slug: RestorableRouteBuilder-typedef
---

```dart
typedef RestorableRouteBuilder<T> =
    Route<T> Function(BuildContext context, Object? arguments)
```

创建一个要添加到 [Navigator] 的 [Route]。

可以使用传入的 `arguments` 来配置该路由。传入的 `context` 是添加该路由所在 [Navigator] 的 `BuildContext`。

由 [Navigator] 中用于添加匿名路由的可恢复方法（如 [NavigatorState.restorablePush]）使用。在这种场景下，[RestorableRouteBuilder] 必须是标注了 `@pragma('vm:entry-point')` 的静态函数。[Navigator] 会在状态恢复期间再次调用它来重新创建该路由。
