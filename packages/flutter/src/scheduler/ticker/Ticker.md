---
title: Ticker
slug: Ticker-class
---

Calls its callback once per animation frame, when enabled.

To obtain a ticker, consider [TickerProvider].

When created, a ticker is initially disabled. Call [start] to enable the ticker.

A [Ticker] can be silenced by setting [muted] to true. While silenced, time still elapses, and [start] and [stop] can still be called, but no callbacks are called.

By convention, the [start] and [stop] methods are used by the ticker's consumer (for example, an [AnimationController]), and the [muted] property is controlled by the [TickerProvider] that created the ticker (for example, a [State] that uses [TickerProviderStateMixin] to silence the ticker when the state's subtree is disabled as defined by [TickerMode]).

See also:

- [TickerProvider], for obtaining a ticker.
- [SchedulerBinding.scheduleFrameCallback], which drives tickers.

## 构造函数

### new

```dart
Ticker(TickerCallback _onTick, {String? debugLabel})
```

Creates a ticker that will call the provided callback once per frame while running.

An optional label can be provided for debugging purposes. That label will appear in the [toString] output in debug builds.

## 实例属性

### debugLabel
An optional label can be provided for debugging purposes.

This label will appear in the [toString] output in debug builds.

### forceFrames
If true, this ticker will request frames using [SchedulerBinding.scheduleForcedFrame] instead of [SchedulerBinding.scheduleFrame].

This allows granular control to advance frames even when frames are typically disabled (e.g. when the app is in the background). This should be used sparingly as it can increase battery usage.

### isActive
no setter
Whether time is elapsing for this [Ticker]. Becomes true when [start] is called and false when [stop] is called.

A ticker can be active yet not be actually ticking (i.e. not be calling the callback). To determine if a ticker is actually ticking, use [isTicking].

### isTicking
no setter
Whether this [Ticker] has scheduled a call to call its callback on the next frame.

A ticker that is [muted] can be active (see [isActive]) yet not be ticking. In that case, the ticker will not call its callback, and [isTicking] will be false, but time will still be progressing.

This will return false if the [SchedulerBinding.lifecycleState] is one that indicates the application is not currently visible (e.g. if the device's screen is turned off).

### muted
no setter
Whether this ticker has been silenced.

While silenced, a ticker's clock can still run, but the callback will not be called.

### muted
When set to true, silences the ticker, so that it is no longer ticking. If a tick is already scheduled, it will unschedule it. This will not unschedule the next frame, though.

When set to false, unsilences the ticker, potentially scheduling a frame to handle the next tick.

By convention, the [muted] property is controlled by the object that created the [Ticker] (typically a [TickerProvider]), not the object that listens to the ticker's ticks.

### scheduled
no setter
Whether this [Ticker] has already scheduled a frame callback.

### shouldScheduleTick
no setter
Whether a tick should be scheduled.

If this is true, then calling [scheduleTick] should succeed.

Reasons why a tick should not be scheduled include:

- A tick has already been scheduled for the coming frame.
- The ticker is not active ([start] has not been called).
- The ticker is not ticking, e.g. because it is [muted] (see [isTicking]).

## 实例方法

### absorbTicker

```dart
void absorbTicker(Ticker originalTicker)
```

Makes this [Ticker] take the state of another ticker, and disposes the other ticker.

This is useful if an object with a [Ticker] is given a new [TickerProvider] but needs to maintain continuity. In particular, this maintains the identity of the [TickerFuture] returned by the [start] function of the original [Ticker] if the original ticker is active.

This ticker must not be active when this method is called.

### describeForError

```dart
DiagnosticsNode describeForError(String name)
```

Adds a debug representation of a [Ticker] optimized for including in error messages.

### dispose

```dart
void dispose()
```

Release the resources used by this object. The object is no longer usable after this method is called.

It is legal to call this method while [isActive] is true, in which case:

- The frame callback that was requested by [scheduleTick], if any, is canceled.
- The future that was returned by [start] does not resolve.
- The future obtained from [TickerFuture.orCancel], if any, resolves with a [TickerCanceled] error.

### scheduleTick

```dart
void scheduleTick({bool rescheduling = false})
```

Schedules a tick for the next frame.

This should only be called if [shouldScheduleTick] is true.

### start

```dart
TickerFuture start()
```

Starts the clock for this [Ticker]. If the ticker is not [muted], then this also starts calling the ticker's callback once per animation frame.

The returned future resolves once the ticker [stop]s ticking. If the ticker is disposed, the future does not resolve. A derivative future is available from the returned [TickerFuture] object that resolves with an error in that case, via [TickerFuture.orCancel].

Calling this sets [isActive] to true.

This method cannot be called while the ticker is active. To restart the ticker, first [stop] it.

By convention, this method is used by the object that receives the ticks (as opposed to the [TickerProvider] which created the ticker).

### stop

```dart
void stop({bool canceled = false})
```

Stops calling this [Ticker]'s callback.

If called with the `canceled` argument set to false (the default), causes the future returned by [start] to resolve. If called with the `canceled` argument set to true, the future does not resolve, and the future obtained from [TickerFuture.orCancel], if any, resolves with a [TickerCanceled] error.

Calling this sets [isActive] to false.

This method does nothing if called when the ticker is inactive.

By convention, this method is used by the object that receives the ticks (as opposed to the [TickerProvider] which created the ticker).

### unscheduleTick

```dart
void unscheduleTick()
```

Cancels the frame callback that was requested by [scheduleTick], if any.

Calling this method when no tick is [scheduled] is harmless.

This method should not be called when [shouldScheduleTick] would return true if no tick was scheduled.

