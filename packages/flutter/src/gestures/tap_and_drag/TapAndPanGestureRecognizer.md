---
title: TapAndPanGestureRecognizer
slug: TapAndPanGestureRecognizer-class
---

{@template flutter.gestures.selectionrecognizers.TapAndPanGestureRecognizer}
识别点击手势以及水平和垂直两个方向上的移动。

无论是否已为正在追踪的主指针赢得竞技场，该识别器都会接受任意轴上的拖动。

另请参阅：

- [BaseTapAndDragGestureRecognizer]，提供了该识别器的主要实现细节的类。
- [TapAndHorizontalDragGestureRecognizer]，一个类似的识别器，在为正在追踪的主指针赢得竞技场之前，只接受水平方向的拖动。
- [PanGestureRecognizer]，一个类似的识别器，只识别移动。
  {@endtemplate}

## 构造函数

### new

```dart
TapAndPanGestureRecognizer({
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
})
```

创建一个用于平面交互的手势识别器。
