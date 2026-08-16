---
title: RoutePresentationCallback
slug: RoutePresentationCallback-typedef
---

```dart
typedef RoutePresentationCallback =
    String Function(NavigatorState navigator, Object? arguments)
```

一个根据给定的 `arguments` 和 `navigator`，向该 `navigator` 添加一个新的可恢复路由，并返回该新路由的不透明 ID 的回调。

通常，这个回调会调用 Navigator 上名称中带有 "restorable" 的某个命令式方法，并返回该方法的返回值。

由 [RestorableRouteFuture.onPresent] 使用。
