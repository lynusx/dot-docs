---
title: TapDragEndDetails
slug: TapDragEndDetails-class
---

[GestureTapDragEndCallback] 的详情，例如连续点击的次数。

另请参阅：

- [BaseTapAndDragGestureRecognizer]，将此信息传递给其 [BaseTapAndDragGestureRecognizer.onDragEnd] 回调。
- [TapDragDownDetails]，[GestureTapDragDownCallback] 的详情。
- [TapDragUpDetails]，[GestureTapDragUpCallback] 的详情。
- [TapDragStartDetails]，[GestureTapDragStartCallback] 的详情。
- [TapDragUpdateDetails]，[GestureTapDragUpdateCallback] 的详情。

## 构造函数

### new

```dart
TapDragEndDetails({
  Offset globalPosition = Offset.zero,
  Offset? localPosition,
  Velocity velocity = Velocity.zero,
  double? primaryVelocity,
  required int consecutiveTapCount,
})
```

为 [GestureTapDragEndCallback] 创建详情。

## 实例属性

### consecutiveTapCount

如果此次点击属于一系列点击中的一个，则该值表示此次点击在该系列中的序号。

### globalPosition

重写
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### localPosition

重写
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}

### primaryVelocity

指针停止接触屏幕时，沿主轴方向移动的速度，单位为逻辑像素/秒。

如果 [GestureTapDragEndCallback] 用于一维拖动（例如水平或垂直拖动），则该值为 [velocity] 沿主轴方向（分别对应水平或垂直方向）的分量。否则，如果 [GestureTapDragEndCallback] 用于二维拖动（例如平移），则该值为 null。

如果构造函数中未指定，默认为 null。

### velocity

指针停止接触屏幕时的移动速度。

如果构造函数中未指定，默认为零。
