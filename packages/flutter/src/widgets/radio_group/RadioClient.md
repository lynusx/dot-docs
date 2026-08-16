---
title: RadioClient
slug: RadioClient-mixin
---

[RadioGroupRegistry] 的客户端。

通常会被混入（mixed with）某个 [State]。

要向某个 [RadioGroupRegistry] 注册，将该 registry 赋值给 [registry]。

要从先前的 [RadioGroupRegistry] 中注销，可以给 [registry] 赋一个不同的值，或将其设为 null。

## 实例属性

### enabled

无 setter
该 radio 是否启用。

如果为 false，registry 在处理键盘导航时会跳过该客户端。

### focusNode

无 setter
该 radio 的焦点节点。

registry 用它来提供键盘支持等附加功能。

### radioValue

无 setter
该 radio 所代表的值。

registry 用它来提供键盘支持等附加功能。

### registry

无 setter
该客户端所注册的 [RadioGroupRegistry]。

设置此属性会自动向新值注册，并从旧值注销。

在 dispose 时应将其设为 null。

### tristate

无 setter
该 radio 是否支持切换（toggle）。

registry 用它来提供键盘支持等附加功能。
