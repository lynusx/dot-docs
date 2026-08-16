---
title: TapDragStartDetails
slug: TapDragStartDetails-class
---

[GestureTapDragStartCallback] 的详情，例如连续点击的次数。

另请参阅：

- [BaseTapAndDragGestureRecognizer]，将此信息传递给其 [BaseTapAndDragGestureRecognizer.onDragStart] 回调。
- [TapDragDownDetails]，[GestureTapDragDownCallback] 的详情。
- [TapDragUpDetails]，[GestureTapDragUpCallback] 的详情。
- [TapDragUpdateDetails]，[GestureTapDragUpdateCallback] 的详情。
- [TapDragEndDetails]，[GestureTapDragEndCallback] 的详情。

## 构造函数

### new

```dart
TapDragStartDetails({
  required Offset globalPosition,
  required Offset localPosition,
  Duration? sourceTimeStamp,
  PointerDeviceKind? kind,
  required int consecutiveTapCount,
})
```

为 [GestureTapDragStartCallback] 创建详情。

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

### sourceTimeStamp

触发该拖动事件的源指针事件所记录的时间戳。

如果该事件由无障碍功能等代理事件触发，则可能为 null。
