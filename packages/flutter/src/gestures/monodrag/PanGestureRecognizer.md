---
title: PanGestureRecognizer
slug: PanGestureRecognizer-class
---

识别水平和垂直两个方向上的移动手势。

另请参阅：

- [ImmediateMultiDragGestureRecognizer]，一个类似的识别器，独立追踪每个触点。
- [DelayedMultiDragGestureRecognizer]，一个类似的识别器，独立追踪每个触点，但要等一段时间过去后才开始。

## 构造函数

### new

```dart
PanGestureRecognizer({
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter allowedButtonsFilter,
})
```

创建一个用于追踪平面上移动的手势识别器。
