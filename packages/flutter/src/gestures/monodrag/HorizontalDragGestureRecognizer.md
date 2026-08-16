---
title: HorizontalDragGestureRecognizer
slug: HorizontalDragGestureRecognizer-class
---

识别水平方向的移动手势。

用于水平滚动。

另请参阅：

- [VerticalDragGestureRecognizer]，一个类似的识别器，但用于识别垂直移动。
- [MultiDragGestureRecognizer]，一系列独立追踪每个触点的手势识别器。

## 构造函数

### new

```dart
HorizontalDragGestureRecognizer({
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter allowedButtonsFilter,
})
```

为水平轴上的交互创建一个手势识别器。

{@macro flutter.gestures.GestureRecognizer.supportedDevices}
