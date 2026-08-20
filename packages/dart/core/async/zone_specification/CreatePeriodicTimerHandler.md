---
title: CreatePeriodicTimerHandler
slug: CreatePeriodicTimerHandler-typedef
---

```dart
typedef CreatePeriodicTimerHandler =
    Timer Function(
      Zone self,
      ZoneDelegate parent,
      Zone zone,
      Duration period,
      void Function(Timer timer) f,
    )
```

自定义 [Zone.createPeriodicTimer] 实现函数的类型。

用作 [ZoneSpecification.createPeriodicTimer]，以定制新 zone 的行为。

接收注册该处理函数所在的 [Zone] 作为 [self]，一个转发给 [self] 父 zone 处理函数的委托作为 [parent]，以及当前 zone（即发生未捕获错误的 zone）作为 [zone]，该 zone 会以 [self] 作为其父 zone。

回调函数 [f] 和 [period] 是传递给 [zone] 的 [Zone.createPeriodicTimer]（可能是通过 [Timer.periodic] 构造函数）的那些参数。

自定义处理函数可以选择用一个新函数替换 [f]，该新函数在调用 [f] 之前、之后或代替 [f] 执行某些操作，然后调用 `parent.createTimer(zone, replacement)`；也可以实现自己的定时器队列，但这种实现通常仍然依赖 `parent.createTimer` 作为启动方式。

该函数应返回一个 [Timer] 对象，用于查看和控制已安排的定时器回调。

该函数只能通过 [self]、[parent] 或 [zone] 访问与 zone 相关的功能，不应依赖当前 zone（[Zone.current]）。
