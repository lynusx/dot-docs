---
title: HandleUncaughtErrorHandler
slug: HandleUncaughtErrorHandler-typedef
---

```dart
typedef HandleUncaughtErrorHandler =
    void Function(
      Zone self,
      ZoneDelegate parent,
      Zone zone,
      Object error,
      StackTrace stackTrace,
    )
```

自定义 [Zone.handleUncaughtError] 实现函数的类型。

用作 [ZoneSpecification.handleUncaughtError]，以定制新 zone 的行为。

接收注册该处理函数所在的 [Zone] 作为 [self]，一个转发给 [self] 父 zone 处理函数的委托作为 [parent]，以及当前 zone（即发生未捕获错误的 zone）作为 [zone]，该 zone 会以 [self] 作为其父 zone。

[error] 和 [stackTrace] 是在 [zone] 中未被捕获的错误和堆栈跟踪。

该函数只能通过 [self]、[parent] 或 [zone] 访问与 zone 相关的功能，不应依赖当前 zone（[Zone.current]）。

如果该未捕获错误处理函数抛出异常，该错误将被传递给 `parent.handleUncaughtError`。如果抛出的对象就是 [error]，则该抛出会被视为重新抛出，并保留原始的 [stackTrace]。这使得异步错误得以离开该错误 zone。
