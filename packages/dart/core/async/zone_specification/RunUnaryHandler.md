---
title: RunUnaryHandler
slug: RunUnaryHandler-typedef
---

```dart
typedef RunUnaryHandler =
    R Function<R, T>(
      Zone self,
      ZoneDelegate parent,
      Zone zone,
      R Function(T arg) f,
      T arg,
    )
```

自定义 [Zone.runUnary] 实现函数的类型。

用作 [ZoneSpecification.runUnary]，以定制新 zone 的行为。

接收注册该处理函数所在的 [Zone] 作为 [self]，一个转发给 [self] 父 zone 处理函数的委托作为 [parent]，以及当前 zone（即发生未捕获错误的 zone）作为 [zone]，该 zone 会以 [self] 作为其父 zone。

函数 [f] 以及值 [arg] 是传递给 [zone] 的 [Zone.runUnary] 的函数和参数。

[Zone.runUnary] 的默认行为是在当前 zone（[zone]）中用参数 [arg] 调用 [f]。自定义处理函数可以在调用 [f] 之前、之后或代替调用 [f] 来执行其他操作。

该函数只能通过 [self]、[parent] 或 [zone] 访问与 zone 相关的功能，不应依赖当前 zone（[Zone.current]）。
