---
title: VerticalDragGestureRecognizer
slug: VerticalDragGestureRecognizer-class
---

识别垂直方向的移动手势。

用于垂直滚动。

另请参阅：

- [HorizontalDragGestureRecognizer]，一个类似的识别器，但用于识别水平移动。
- [MultiDragGestureRecognizer]，一系列独立追踪每个触点的手势识别器。

## 构造函数

### new

```dart
VerticalDragGestureRecognizer({
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter allowedButtonsFilter,
})
```

为垂直轴上的交互创建一个手势识别器。

{@macro flutter.gestures.GestureRecognizer.supportedDevices}
