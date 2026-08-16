---
title: TapAndHorizontalDragGestureRecognizer
slug: TapAndHorizontalDragGestureRecognizer-class
---

识别点击手势以及水平方向上的移动。

在该识别器为正在追踪的主指针赢得竞技场之前，它只接受水平轴上的拖动。如果在该识别器赢得竞技场之后检测到拖动，则会接受任意轴上的拖动。

另请参阅：

- [BaseTapAndDragGestureRecognizer]，提供了该识别器的主要实现细节的类。
- [TapAndPanGestureRecognizer]，一个类似的识别器，无论是否已为正在追踪的主指针赢得竞技场，都会接受任意轴上的拖动。
- [HorizontalDragGestureRecognizer]，一个类似的识别器，只识别水平移动。

## 构造函数

### new

```dart
TapAndHorizontalDragGestureRecognizer({
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
})
```

为水平轴上的交互创建一个手势识别器。

{@macro flutter.gestures.GestureRecognizer.supportedDevices}
