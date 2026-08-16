---
title: ForcePressDetails
slug: ForcePressDetails-class
---

供使用 [GestureForcePressStartCallback]、[GestureForcePressPeakCallback]、[GestureForcePressEndCallback] 或 [GestureForcePressUpdateCallback] 的回调使用的详情对象。

另请参阅：

- [ForcePressGestureRecognizer.onStart]、[ForcePressGestureRecognizer.onPeak]、[ForcePressGestureRecognizer.onEnd] 和 [ForcePressGestureRecognizer.onUpdate]，它们都使用 [ForcePressDetails]。

## 构造函数

### new

```dart
ForcePressDetails({
  required Offset globalPosition,
  Offset? localPosition,
  required double pressure,
})
```

为 [GestureForcePressStartCallback]、[GestureForcePressPeakCallback] 或 [GestureForcePressEndCallback] 创建详情对象。

## 实例属性

### globalPosition

覆盖
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### localPosition

覆盖
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}

### pressure

指针在屏幕上的压力值。
