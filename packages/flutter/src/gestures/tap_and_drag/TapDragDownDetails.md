---
title: TapDragDownDetails
slug: TapDragDownDetails-class
---

[GestureTapDragDownCallback] 的详情，例如连续点击的次数。

另请参阅：

- [BaseTapAndDragGestureRecognizer]，将此信息传递给其 [BaseTapAndDragGestureRecognizer.onTapDown] 回调。
- [TapDragUpDetails]，[GestureTapDragUpCallback] 的详情。
- [TapDragStartDetails]，[GestureTapDragStartCallback] 的详情。
- [TapDragUpdateDetails]，[GestureTapDragUpdateCallback] 的详情。
- [TapDragEndDetails]，[GestureTapDragEndCallback] 的详情。

## 构造函数

### new

```dart
TapDragDownDetails({
  required Offset globalPosition,
  required Offset localPosition,
  PointerDeviceKind? kind,
  required int consecutiveTapCount,
})
```

为 [GestureTapDragDownCallback] 创建详情。

## 实例属性

### consecutiveTapCount

如果此次点击属于一系列点击中的一个，则该值表示此次点击在该系列中的序号。

### globalPosition

重写
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### kind

触发该事件的设备类型。

### localPosition

重写
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}
