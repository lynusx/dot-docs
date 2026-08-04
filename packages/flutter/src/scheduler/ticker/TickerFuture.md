---
title: TickerFuture
slug: TickerFuture-class
---

An object representing an ongoing [Ticker] sequence.

The [Ticker.start] method returns a [TickerFuture]. The [TickerFuture] will complete successfully if the [Ticker] is stopped using [Ticker.stop] with the `canceled` argument set to false (the default).

If the [Ticker] is disposed without being stopped, or if it is stopped with `canceled` set to true, then this Future will never complete. For this reason, [TickerFuture]s should generally not be awaited, as they risk hanging indefinitely if the [Ticker] is canceled or muted before the animation completes.

Methods returning a [TickerFuture] are typically marked with `@awaitNotRequired` (or similar annotations) to signal that ignoring the Future is the intended pattern. Callers who need to react to completion should use [whenComplete] to handle both success and cancellation safely.

This class works like a normal [Future], but has an additional property, [orCancel], which returns a derivative [Future] that completes with an error if the [Ticker] that returned the [TickerFuture] was stopped with `canceled` set to true, or if it was disposed without being stopped.

To run a callback when either this future resolves or when the ticker is canceled, use [whenCompleteOrCancel].

## 构造函数

### complete

```dart
TickerFuture.complete()
```

Creates a [TickerFuture] instance that represents an already-complete [Ticker] sequence.

This is useful for implementing objects that normally defer to a [Ticker] but sometimes can skip the ticker because the animation is of zero duration, but which still need to represent the completed animation in the form of a [TickerFuture].

## 实例属性

### orCancel
no setter
A future that resolves when this future resolves or throws when the ticker is canceled.

If this property is never accessed, then canceling the ticker does not throw any exceptions. Once this property is accessed, though, if the corresponding ticker is canceled, then the [Future] returned by this getter will complete with an error, and if that error is not caught, there will be an uncaught exception in the current zone.

## 实例方法

### whenCompleteOrCancel

```dart
void whenCompleteOrCancel(VoidCallback callback)
```

Calls `callback` either when this future resolves or when the ticker is canceled.

Calling this method registers an exception handler for the [orCancel] future, so even if the [orCancel] property is accessed, canceling the ticker will not cause an uncaught exception in the current zone.

