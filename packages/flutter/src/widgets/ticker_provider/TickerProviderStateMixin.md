---
title: TickerProviderStateMixin
slug: TickerProviderStateMixin-mixin
---

提供根据 [TickerMode] 配置、仅在当前组件树处于启用状态时才计时的 [Ticker] 对象。

要在使用此 mixin 的类中创建 [AnimationController]，每次创建新的动画控制器时都应把 `vsync: this` 传给该动画控制器的构造函数。

如果在 [State] 的生命周期内只需要单个 [Ticker]（例如只有单个 [AnimationController]），使用 [SingleTickerProviderStateMixin] 会更高效。这是常见情形。

需要创建多个 [AnimationController] 时，用一个混入 [TickerProviderStateMixin] 的单一 state 作为所有 [AnimationController] 的 vsync，比为每个创建单独混入 [SingleTickerProviderStateMixin] 的 state 更高效。
