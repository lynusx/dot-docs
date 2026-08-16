---
title: TapDragUpdateDetails
slug: TapDragUpdateDetails-class
---

[GestureTapDragUpdateCallback] 的详情，例如连续点击的次数。

另请参阅：

- [BaseTapAndDragGestureRecognizer]，将此信息传递给其 [BaseTapAndDragGestureRecognizer.onDragUpdate] 回调。
- [TapDragDownDetails]，[GestureTapDragDownCallback] 的详情。
- [TapDragUpDetails]，[GestureTapDragUpCallback] 的详情。
- [TapDragStartDetails]，[GestureTapDragStartCallback] 的详情。
- [TapDragEndDetails]，[GestureTapDragEndCallback] 的详情。

## 构造函数

### new

```dart
TapDragUpdateDetails({
  required Offset globalPosition,
  required Offset localPosition,
  Duration? sourceTimeStamp,
  Offset delta = Offset.zero,
  double? primaryDelta,
  PointerDeviceKind? kind,
  required Offset offsetFromOrigin,
  required Offset localOffsetFromOrigin,
  required int consecutiveTapCount,
})
```

为 [GestureTapDragUpdateCallback] 创建详情。

如果 [primaryDelta] 非空，则其值必须与 [delta] 中的某一坐标分量相匹配，且另一坐标分量必须为零。

## 实例属性

### consecutiveTapCount

如果此次点击属于一系列点击中的一个，则该值表示此次点击在该系列中的序号。

### delta

自上次更新以来，指针在事件接收者的坐标空间中移动的量。

如果 [GestureTapDragUpdateCallback] 用于一维拖动（例如水平或垂直拖动），则该偏移量只包含该方向上的分量（即另一方向上的坐标分量为零）。

如果构造函数中未指定，默认为零。

### globalPosition

重写
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### kind

触发该事件的设备类型。

### localOffsetFromOrigin

在此回调被触发时，从拖动最初接触屏幕的点，到指针当前所在位置（即当前的 [localPosition]）之间的本地增量偏移。

对于会追踪连续点击次数的 [GestureRecognizer] 而言，此偏移量与最近发生的 [PointerDownEvent] 相关联。

### localPosition

重写
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}

### offsetFromOrigin

在此回调被触发时，从拖动最初接触屏幕的点，到指针当前所在位置（即当前的 [globalPosition]）之间的全局增量偏移。

对于会追踪连续点击次数的 [GestureRecognizer] 而言，此偏移量与最近发生的 [PointerDownEvent] 相关联。

### primaryDelta

自上次更新以来，指针沿主轴方向在事件接收者的坐标空间中移动的量。

如果 [GestureTapDragUpdateCallback] 用于一维拖动（例如水平或垂直拖动），则该值为 [delta] 沿主轴方向（分别对应水平或垂直方向）的分量。否则，如果 [GestureTapDragUpdateCallback] 用于二维拖动（例如平移），则该值为 null。

如果构造函数中未指定，默认为 null。

### sourceTimeStamp

触发该拖动事件的源指针事件所记录的时间戳。

如果该事件由无障碍功能等代理事件触发，则可能为 null。
