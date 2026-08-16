---
title: PointerEventResampler
slug: PointerEventResampler-class
---

用于指针事件重新采样的类。

此类的一个实例可用于对一系列指针事件进行重新采样。对于多点触控支持，预计会使用多个实例。采样频率和采样偏移量由调用者决定。

使用此类可以获得平滑的触摸事件处理效果，但代价是增加一些延迟。对于传感器频率较低，或频率不是显示频率整数倍（例如 120Hz 输入配合 90Hz 显示）的设备，此类尤为有用。

支持以下指针事件类型：[PointerAddedEvent]、[PointerHoverEvent]、[PointerDownEvent]、[PointerMoveEvent]、[PointerCancelEvent]、[PointerUpEvent]、[PointerRemovedEvent]。

目前重新采样仅限于事件的位置和偏移量。除 [PointerAddedEvent] 外，所有指针事件类型都会被重新采样。只有当位置发生变化时，才会生成 [PointerHoverEvent] 和 [PointerMoveEvent]。

## 实例属性

### hasPendingEvents

无设置器
如果调用 [sample] 能分发更多事件，则返回 `true`。

### isDown

无设置器
如果指针当前处于按下状态，则返回 `true`。

### isTracked

无设置器
如果指针当前正被追踪，则返回 `true`。

## 实例方法

### addEvent

```dart
void addEvent(PointerEvent event)
```

将指针 `event` 加入队列以进行重新采样。

### sample

```dart
void sample(
  Duration sampleTime,
  Duration nextSampleTime,
  HandleEventCallback callback,
)
```

通过调用 [callback]，分发指定 `sampleTime` 的重新采样指针事件。

如果自上次采样以来发生变化的状态不只是位置，此方法可能会分发多个事件。

调用 [callback] 时不得添加或采样事件。

`nextSampleTime` 取正值可以让抬起和移除事件提前得到处理。这能改善这类事件的重新采样效果，这对于快速滑动（fling）动画很重要。

### stop

```dart
void stop(HandleEventCallback callback)
```

停止重新采样。

此方法会通过调用 [callback] 来分发待处理的事件，并重置内部状态。
