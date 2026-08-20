---
title: runZonedGuarded
slug: runZonedGuarded-function
---

```dart
R? runZonedGuarded(
  R body(),
  void onError(Object error, StackTrace stack), {
  Map<Object?, Object?>? zoneValues,
  ZoneSpecification? zoneSpecification,
})
```

在其自身的错误 zone 中运行 [body]。

基于 [zoneSpecification] 和 [zoneValues]，使用 [Zone.fork] 创建一个新的 zone，然后在该 zone 中运行 [body] 并返回结果。

[onError] 函数被用于 _两个_ 用途：一是通过覆盖 [zoneSpecification] 中的 [ZoneSpecification.handleUncaughtError]（如果有的话）来处理异步错误；二是处理调用 [body] 时同步抛出的错误。

如果 [body] 中同步发生了错误，那么在 [onError] 处理函数中抛出会使 `runZonedGuarded` 的调用抛出该错误，否则 `runZonedGuarded` 的调用将返回 `null`。

创建的 zone 始终是一个 _错误 zone_。Future 中的异步错误永远不会跨越 [Zone.errorZone] 不同的 zone 之间的边界。这种行为的一个后果是：在创建的 zone 中以错误方式完成的 [Future]，如果在属于不同错误 zone 的 zone 中使用，看起来就会永远不会完成。在无法访问该错误的 zone 中多次尝试使用该 future，会导致该错误在其原始错误 zone 中被 _再次_ 报告。
