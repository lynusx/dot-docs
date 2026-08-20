---
title: ScheduleMicrotaskHandler
slug: ScheduleMicrotaskHandler-typedef
---

```dart
typedef ScheduleMicrotaskHandler =
    void Function(Zone self, ZoneDelegate parent, Zone zone, void Function() f)
```

自定义 [Zone.scheduleMicrotask] 实现函数的类型。

用作 [ZoneSpecification.scheduleMicrotask]，以定制新 zone 的行为。

接收注册该处理函数所在的 [Zone] 作为 [self]，一个转发给 [self] 父 zone 处理函数的委托作为 [parent]，以及当前 zone（即发生未捕获错误的 zone）作为 [zone]，该 zone 会以 [self] 作为其父 zone。

函数 [f] 是传递给 [zone] 的 [Zone.scheduleMicrotask] 的那个函数。

自定义处理函数可以选择用一个新函数替换 [f]，该新函数在调用 [f] 之前、之后或代替 [f] 执行某些操作，然后调用 `parent.scheduleMicrotask(zone, replacement)`；也可以实现自己的微任务调度队列，但这种实现通常仍然依赖 `parent.scheduleMicrotask` 作为启动方式。

该函数只能通过 [self]、[parent] 或 [zone] 访问与 zone 相关的功能，不应依赖当前 zone（[Zone.current]）。
