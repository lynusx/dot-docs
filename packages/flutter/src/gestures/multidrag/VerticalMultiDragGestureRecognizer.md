---
title: VerticalMultiDragGestureRecognizer
slug: VerticalMultiDragGestureRecognizer-class
---

以每个指针为单位，识别垂直方向上的移动手势。

与 [VerticalDragGestureRecognizer] 不同，[VerticalMultiDragGestureRecognizer] 会分别监听每个指针，这意味着如果屏幕上有多个指针接触，可以同时识别多个拖动手势。

另请参阅：

- [VerticalDragGestureRecognizer]，一个只关注垂直移动的手势识别器。
- [ImmediateMultiDragGestureRecognizer]，一个类似的识别器，但没有要求拖动必须从垂直方向开始的限制。
- [HorizontalMultiDragGestureRecognizer]，只识别从水平方向开始的拖动。

## 构造函数

### new

```dart
VerticalMultiDragGestureRecognizer({
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter? allowedButtonsFilter,
})
```

创建一个手势识别器，用于同时追踪多个指针，但仅当它们首先向垂直方向移动时才生效。

{@macro flutter.gestures.GestureRecognizer.supportedDevices}
