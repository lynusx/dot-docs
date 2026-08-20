---
title: unawaited
slug: unawaited-function
---

```dart
void unawaited(Future<void>? future)
```

显式忽略一个 Future。

并非所有 Future 都需要被等待（await）。Dart 的 linter 提供了一个可选的["unawaited futures" 检查规则](https://dart.dev/lints/unawaited_futures)，用于强制要求异步函数中可能出现的 Future（静态类型为 [Future] 或 `Future?` 的表达式）以某种方式被处理。如果某个特定的 Future 值不需要被等待，可以对它调用 `unawaited(...)`，这样就能避免触发该 lint 规则，原因很简单：该表达式不再具有 [Future] 类型。使用 `unawaited` 不会产生其他任何效果。你应该使用 `unawaited` 来表达"刻意不等待此 Future"这一意图。

如果该 Future 以错误完成，那么不等待它很可能是一个失误。该错误仍然会发生，并且除非同一个 Future 在别处也被等待（或以其他方式处理），否则会被视为未处理的错误。正因如此，`unawaited` 只应用于预期会以某个值完成的 Future。如果你连该 Future 可能产生的错误也不关心，可以改用 [FutureExtensions.ignore]。
