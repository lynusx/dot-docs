---
title: PrintHandler
slug: PrintHandler-typedef
---

```dart
typedef PrintHandler =
    void Function(Zone self, ZoneDelegate parent, Zone zone, String line)
```

自定义 [Zone.print] 实现函数的类型。

用作 [ZoneSpecification.print]，以定制新 zone 的行为。

接收注册该处理函数所在的 [Zone] 作为 [self]，一个转发给 [self] 父 zone 处理函数的委托作为 [parent]，以及当前 zone（即发生未捕获错误的 zone）作为 [zone]，该 zone 会以 [self] 作为其父 zone。

字符串 [line] 是传递给 [zone] 的 [Zone.print]（可能是通过全局 [print] 函数）的那个参数。

自定义处理函数可以拦截打印操作，并将其重定向到控制台以外的其他目标。

该函数只能通过 [self]、[parent] 或 [zone] 访问与 zone 相关的功能，不应依赖当前 zone（[Zone.current]）。
