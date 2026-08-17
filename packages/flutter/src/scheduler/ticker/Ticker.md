---
title: Ticker
slug: Ticker-class
---

启用时，每个动画帧调用一次其回调。

要获取 ticker，可以考虑使用 [TickerProvider]。

ticker 创建时初始处于禁用状态。调用 [start] 可启用该 ticker。

可以通过将 [muted] 设为 true 来静音一个 [Ticker]。静音期间，时间仍会流逝，[start] 和 [stop] 仍可调用，但不会调用回调。

按照惯例，[start] 和 [stop] 方法由 ticker 的使用方（例如 [AnimationController]）调用，而 [muted] 属性则由创建该 ticker 的 [TickerProvider] 控制（例如某个使用 [TickerProviderStateMixin] 的 [State]，会在其子树按 [TickerMode] 的定义被禁用时对 ticker 静音）。

另请参阅：

- [TickerProvider]，用于获取 ticker。
- [SchedulerBinding.scheduleFrameCallback]，驱动 ticker 运行的方法。

## 构造函数

### new

```dart
Ticker(TickerCallback _onTick, {String? debugLabel})
```

创建一个 ticker，运行期间会每帧调用一次提供的回调。

可提供一个可选的标签用于调试。在调试构建中，该标签会出现在 [toString] 的输出内容中。

## 实例属性

### debugLabel

可提供一个可选的标签用于调试。

在调试构建中，此标签会出现在 [toString] 的输出内容中。

### forceFrames

如果为 true，此 ticker 会使用 [SchedulerBinding.scheduleForcedFrame] 而不是 [SchedulerBinding.scheduleFrame] 来请求帧。

这样即使在帧通常被禁用的情况下（例如应用处于后台时），也能进行精细控制来推进帧。此选项应谨慎使用，因为它会增加电量消耗。

### isActive

无 setter
此 [Ticker] 是否正在计时。调用 [start] 后变为 true，调用 [stop] 后变为 false。

一个 ticker 可以处于活动状态，却并未真正在 tick（即没有调用回调）。要判断 ticker 是否真正在 tick，请使用 [isTicking]。

### isTicking

无 setter
此 [Ticker] 是否已调度在下一帧调用其回调。

被 [muted] 的 ticker 可以处于活动状态（见 [isActive]），却并不在 tick。在这种情况下，ticker 不会调用其回调，[isTicking] 会是 false，但时间仍会继续推进。

如果 [SchedulerBinding.lifecycleState] 表明应用当前不可见（例如设备屏幕已关闭），此属性会返回 false。

### muted

无 setter
此 ticker 是否已被静音。

静音期间，ticker 的时钟仍可运行，但不会调用回调。

### muted

设为 true 时会静音该 ticker，使其不再 tick。如果已经调度了一次 tick，会将其取消调度，但这不会取消下一帧本身的调度。

设为 false 时会取消该 ticker 的静音，可能会调度一帧来处理下一次 tick。

按照惯例，[muted] 属性由创建该 [Ticker] 的对象（通常是 [TickerProvider]）控制，而不是由监听 ticker tick 事件的对象控制。

### scheduled

无 setter
此 [Ticker] 是否已经调度了一次帧回调。

### shouldScheduleTick

无 setter
是否应该调度一次 tick。

如果为 true，则调用 [scheduleTick] 应当会成功。

不应调度 tick 的原因包括：

- 已经为即将到来的帧调度过一次 tick。
- ticker 未处于活动状态（尚未调用 [start]）。
- ticker 未在 tick，例如因为它处于 [muted] 状态（见 [isTicking]）。

## 实例方法

### absorbTicker

```dart
void absorbTicker(Ticker originalTicker)
```

使此 [Ticker] 承接另一个 ticker 的状态，并释放另一个 ticker。

如果一个持有 [Ticker] 的对象被赋予了一个新的 [TickerProvider]，但仍需要保持连续性，此方法会很有用。特别地，如果原 ticker 处于活动状态，此方法会保留原 [Ticker] 的 [start] 函数所返回的 [TickerFuture] 的标识（identity）。

调用此方法时，此 ticker 必须不处于活动状态。

### describeForError

```dart
DiagnosticsNode describeForError(String name)
```

添加一份针对 [Ticker] 的调试信息表示，专为纳入错误消息而优化。

### dispose

```dart
void dispose()
```

释放此对象所使用的资源。此方法调用后，该对象将不再可用。

在 [isActive] 为 true 时调用此方法是合法的，此时会发生以下情况：

- 若 [scheduleTick] 请求过帧回调，该回调会被取消。
- [start] 返回的 future 不会完成（resolve）。
- 若已从 [TickerFuture.orCancel] 获取过 future，该 future 会以 [TickerCanceled] 错误的形式完成。

### scheduleTick

```dart
void scheduleTick({bool rescheduling = false})
```

为下一帧调度一次 tick。

只应在 [shouldScheduleTick] 为 true 时调用此方法。

### start

```dart
TickerFuture start()
```

启动此 [Ticker] 的时钟。如果该 ticker 未被 [muted]，还会开始每个动画帧调用一次其回调。

一旦 ticker [stop] 后，返回的 future 就会完成。如果 ticker 被释放，该 future 不会完成；此时可通过返回的 [TickerFuture] 对象获取一个派生 future（[TickerFuture.orCancel]），它会以错误的形式完成。

调用此方法会将 [isActive] 设为 true。

ticker 处于活动状态时不能调用此方法。要重新启动 ticker，需先调用 [stop]。

按照惯例，此方法由接收 tick 事件的对象调用（而不是由创建该 ticker 的 [TickerProvider] 调用）。

### stop

```dart
void stop({bool canceled = false})
```

停止调用此 [Ticker] 的回调。

如果调用时 `canceled` 参数设为 false（默认值），会使 [start] 返回的 future 完成。如果调用时 `canceled` 参数设为 true，该 future 不会完成，且若已从 [TickerFuture.orCancel] 获取过 future，该 future 会以 [TickerCanceled] 错误的形式完成。

调用此方法会将 [isActive] 设为 false。

如果调用时 ticker 已处于非活动状态，此方法不会做任何事。

按照惯例，此方法由接收 tick 事件的对象调用（而不是由创建该 ticker 的 [TickerProvider] 调用）。

### unscheduleTick

```dart
void unscheduleTick()
```

取消 [scheduleTick] 请求的帧回调（如果有的话）。

在没有已 [scheduled] 的 tick 时调用此方法是无害的。

如果没有已调度的 tick 时 [shouldScheduleTick] 会返回 true，则不应在这种情况下调用此方法。
