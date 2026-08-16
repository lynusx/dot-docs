---
title: NavigatorFinderCallback
slug: NavigatorFinderCallback-typedef
---

```dart
typedef NavigatorFinderCallback = NavigatorState Function(BuildContext context)
```

一个根据 [BuildContext] 查找 [NavigatorState] 的回调。

由 [RestorableRouteFuture.navigatorFinder] 使用，用来确定新路由应添加到哪个 navigator。
