---
title: TickerFuture
slug: TickerFuture-class
---

表示一个进行中的 [Ticker] 序列的对象。

[Ticker.start] 方法返回一个 [TickerFuture]。如果通过 [Ticker.stop] 停止该 [Ticker] 时 `canceled` 参数设为 false（默认值），[TickerFuture] 会成功完成。

如果 [Ticker] 未经停止就被释放，或者是以 `canceled` 设为 true 的方式停止的，则此 Future 永远不会完成。因此，通常不应该对 [TickerFuture] 使用 await，因为如果 [Ticker] 在动画完成前被取消或静音，会有无限期挂起的风险。

返回 [TickerFuture] 的方法通常会标注 `@awaitNotRequired`（或类似注解），以表明忽略该 Future 正是预期用法。需要在完成时做出响应的调用方应使用 [whenComplete]，以同时安全地处理成功与取消这两种情况。

此类的行为类似普通的 [Future]，但多了一个附加属性 [orCancel]：它返回一个派生的 [Future]，如果返回该 [TickerFuture] 的 [Ticker] 是以 `canceled` 设为 true 的方式停止的，或者是未经停止就被释放的，这个派生 Future 会以错误的形式完成。

要在此 future 完成或 ticker 被取消这两种情形下都运行某个回调，可使用 [whenCompleteOrCancel]。

## 构造函数

### complete

```dart
TickerFuture.complete()
```

创建一个 [TickerFuture] 实例，表示一个已经完成的 [Ticker] 序列。

这在实现某些对象时很有用：这些对象通常依赖于 [Ticker]，但有时因为动画时长为零而可以跳过 ticker，此时仍需要以 [TickerFuture] 的形式表示这个已完成的动画。

## 实例属性

### orCancel

无 setter
一个 future：当此 future 完成时随之完成，当 ticker 被取消时抛出异常。

如果从未访问过此属性，取消 ticker 就不会抛出任何异常。但一旦访问了此属性，若对应的 ticker 被取消，此 getter 返回的 [Future] 就会以错误的形式完成；如果该错误未被捕获，当前 zone 中就会出现一个未捕获的异常。

## 实例方法

### whenCompleteOrCancel

```dart
void whenCompleteOrCancel(VoidCallback callback)
```

在此 future 完成时或 ticker 被取消时调用 `callback`。

调用此方法会为 [orCancel] future 注册一个异常处理器，因此即使访问了 [orCancel] 属性，取消 ticker 也不会在当前 zone 中导致未捕获的异常。
