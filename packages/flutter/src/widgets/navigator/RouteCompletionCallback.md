---
title: RouteCompletionCallback
slug: RouteCompletionCallback-typedef
---

```dart
typedef RouteCompletionCallback<T> = void Function(T result)
```

用于处理已完成的 [Route] 的结果的回调。

该路由的返回值（例如对于 void 路由可以为 null）会传给这个回调。

由 [RestorableRouteFuture.onComplete] 使用。
