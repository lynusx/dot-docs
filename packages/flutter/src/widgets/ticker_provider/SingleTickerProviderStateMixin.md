---
title: SingleTickerProviderStateMixin
slug: SingleTickerProviderStateMixin-mixin
---

提供一个根据 [TickerMode] 配置、仅在当前组件树处于启用状态时才计时的单个 [Ticker]。

要在只使用单个 [AnimationController] 的 [State] 中创建该 [AnimationController]，混入此类，然后把 `vsync: this` 传给该动画控制器的构造函数。

此 mixin 仅支持提供单个 ticker。如果在 [State] 的生命周期内可能存在多个 [AnimationController] 对象，请改用完整的 [TickerProviderStateMixin]。
