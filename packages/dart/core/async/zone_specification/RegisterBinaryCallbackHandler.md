---
title: RegisterBinaryCallbackHandler
slug: RegisterBinaryCallbackHandler-typedef
---

```dart
typedef RegisterBinaryCallbackHandler =
    ZoneBinaryCallback<R, T1, T2> Function<R, T1, T2>(
      Zone self,
      ZoneDelegate parent,
      Zone zone,
      R Function(T1 arg1, T2 arg2) f,
    )
```

自定义 [Zone.registerBinaryCallback] 实现函数的类型。

用作 [ZoneSpecification.registerBinaryCallback]，以定制新 zone 的行为。

接收注册该处理函数所在的 [Zone] 作为 [self]，一个转发给 [self] 父 zone 处理函数的委托作为 [parent]，以及当前 zone（即发生未捕获错误的 zone）作为 [zone]，该 zone 会以 [self] 作为其父 zone。

函数 [f] 是传递给 [zone] 的 [Zone.registerBinaryCallback] 的那个函数。

该处理函数应返回函数 [f] 本身，或返回另一个替代 [f] 的函数——通常做法是把 [f] 包装进一个函数中，在调用 [f] 前后再额外做一些操作
