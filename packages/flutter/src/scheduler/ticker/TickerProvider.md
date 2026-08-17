---
title: TickerProvider
slug: TickerProvider-class
---

由可分发 [Ticker] 对象的类实现的接口。

要获取 [TickerProvider]，可以考虑混入（mixin）[TickerProviderStateMixin]（总是可用）或 [SingleTickerProviderStateMixin]（可用时效率更高），使某个 [State] 子类实现 [TickerProvider]。之后可将该 [State] 传给更底层的组件或其他相关对象。这样可以确保生成的 [Ticker] 只在该 [State] 的子树处于启用状态（由 [TickerMode] 定义）时才会 tick。

在组件测试中，[WidgetTester] 对象同样是一个 [TickerProvider]。

任何希望在每次帧触发时收到通知的对象都可以使用 Ticker，但最常见的用法是通过 [AnimationController] 间接使用。[AnimationController] 需要 [TickerProvider] 来获取其 [Ticker]。

## 构造函数

### new

```dart
const TickerProvider()
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可用于 const 表达式中。

## 实例方法

### createTicker

```dart
Ticker createTicker(TickerCallback onTick)
```

使用给定的回调创建一个 ticker。

所提供 ticker 的具体种类取决于 ticker provider 的种类。
