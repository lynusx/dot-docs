---
title: ImmediateMultiDragGestureRecognizer
slug: ImmediateMultiDragGestureRecognizer-class
---

以每个指针为单位，识别水平和垂直两个方向上的移动手势。

与 [PanGestureRecognizer] 不同，[ImmediateMultiDragGestureRecognizer] 会分别监听每个指针，这意味着如果屏幕上有多个指针接触，可以同时识别多个拖动手势。

另请参阅：

- [PanGestureRecognizer]，无论涉及多少根手指，它一次只识别一个拖动手势。
- [HorizontalMultiDragGestureRecognizer]，只识别从水平方向开始的拖动。
- [VerticalMultiDragGestureRecognizer]，只识别从垂直方向开始的拖动。
- [DelayedMultiDragGestureRecognizer]，只识别在长按手势之后才开始的拖动。

## 构造函数

### new

```dart
ImmediateMultiDragGestureRecognizer({
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter? allowedButtonsFilter,
})
```

创建一个用于同时追踪多个指针的手势识别器。

{@macro flutter.gestures.GestureRecognizer.supportedDevices}
