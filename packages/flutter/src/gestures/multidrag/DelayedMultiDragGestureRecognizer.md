---
title: DelayedMultiDragGestureRecognizer
slug: DelayedMultiDragGestureRecognizer-class
---

在延迟一段时间后，以每个指针为单位识别水平和垂直两个方向上的移动手势。

与 [ImmediateMultiDragGestureRecognizer] 不同，[DelayedMultiDragGestureRecognizer] 会等待一段 [delay] 时间后才识别拖动。如果指针在延迟结束前移动超过 [kTouchSlop]，该手势就不会被识别。

与 [PanGestureRecognizer] 不同，[DelayedMultiDragGestureRecognizer] 会分别监听每个指针，这意味着如果屏幕上有多个指针接触，可以同时识别多个拖动手势。

另请参阅：

- [ImmediateMultiDragGestureRecognizer]，一个类似的识别器，但没有延迟。
- [PanGestureRecognizer]，无论涉及多少根手指，它一次只识别一个拖动手势。

## 构造函数

### new

```dart
DelayedMultiDragGestureRecognizer({
  Duration delay = kLongPressTimeout,
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter? allowedButtonsFilter,
})
```

创建一个在延迟后以每个指针为单位工作的拖动识别器。

要使拖动手势被该识别器识别，指针必须在原地保持不动 [delay] 这段时间（允许有不超过 [kTouchSlop] 的偏差）。[delay] 默认使用 [kLongPressTimeout]，以与 [LongPressGestureRecognizer] 保持一致，但可以为特定行为进行更改。

{@macro flutter.gestures.GestureRecognizer.supportedDevices}

## 实例属性

### delay

指针必须在原地保持不动多长时间，该拖动手势才会被识别。
