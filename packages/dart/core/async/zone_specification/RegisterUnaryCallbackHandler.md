---
title: RegisterUnaryCallbackHandler
slug: RegisterUnaryCallbackHandler-typedef
---

```dart
typedef RegisterUnaryCallbackHandler =
    ZoneUnaryCallback<R, T> Function<R, T>(
      Zone self,
      ZoneDelegate parent,
      Zone zone,
      R Function(T arg) f,
    )
```

自定义 [Zone.registerUnaryCallback] 实现函数的类型。

用作 [ZoneSpecification.registerUnaryCallback]，以定制新 zone 的行为。

接收注册该处理函数所在的 [Zone] 作为 [self]，一个转发给 [self] 父 zone 处理函数的委托作为 [parent]，以及当前 zone（即发生未捕获错误的 zone）作为 [zone]，该 zone 会以 [self] 作为其父 zone。

函数 [f] 是传递给 [zone] 的 [Zone.registerUnaryCallback] 的那个函数。

该处理函数应返回函数 [f] 本身，或返回另一个替代 [f] 的函数——通常做法是把 [f] 包装进一个函数中，在调用 [f] 前后再额外做一些操作

该函数只能通过 [self]、[parent] 或 [zone] 访问与 zone 相关的功能，不应依赖当前 zone（[Zone.current]）。
