---
title: ForkHandler
slug: ForkHandler-typedef
---

```dart
typedef ForkHandler =
    Zone Function(
      Zone self,
      ZoneDelegate parent,
      Zone zone,
      ZoneSpecification? specification,
      Map<Object?, Object?>? zoneValues,
    )
```

自定义 [Zone.fork] 实现函数的类型。

用作 [ZoneSpecification.fork]，以定制新 zone 的行为。

接收注册该处理函数所在的 [Zone] 作为 [self]，一个转发给 [self] 父 zone 处理函数的委托作为 [parent]，以及当前 zone（即发生未捕获错误的 zone）作为 [zone]，该 zone 会以 [self] 作为其父 zone。

该处理函数应创建一个以 [zone] 为直接父 zone 的新 zone。

[specification] 和 [zoneValues] 是传递给 [zone] 的 [Zone.fork] 的那些参数，它们指定了新 zone 应具有的自定义 zone 处理函数和 zone 变量。

自定义处理函数可以在调用 `parent.fork(zone, specification, zoneValues)` 之前更改 specification 或 zone 变量，但必须调用 [parent] 的 [ZoneDelegate.fork]，才能创建出一个有效的 [Zone] 对象。

该函数只能通过 [self]、[parent] 或 [zone] 访问与 zone 相关的功能，不应依赖当前 zone（[Zone.current]）。
