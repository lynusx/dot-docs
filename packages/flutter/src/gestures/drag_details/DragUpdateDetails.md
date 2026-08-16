---
title: DragUpdateDetails
slug: DragUpdateDetails-class
---

供使用 [GestureDragUpdateCallback] 的回调使用的详情对象。

另请参阅：

- [DragGestureRecognizer.onUpdate]，使用 [GestureDragUpdateCallback]。
- [DragDownDetails]，[GestureDragDownCallback] 所用的详情对象。
- [DragStartDetails]，[GestureDragStartCallback] 所用的详情对象。
- [DragEndDetails]，[GestureDragEndCallback] 所用的详情对象。

## 构造函数

### new

```dart
DragUpdateDetails({
  required Offset globalPosition,
  Offset? localPosition,
  Duration? sourceTimeStamp,
  Offset delta = Offset.zero,
  double? primaryDelta,
  PointerDeviceKind? kind,
})
```

为 [GestureDragUpdateCallback] 创建详情对象。

如果 [primaryDelta] 非 null，其值必须与 [delta] 的某一坐标分量相匹配，且另一个坐标分量必须为零。

## 实例属性

### delta

自上一次更新以来，指针在事件接收方坐标空间中移动的距离。

如果 [GestureDragUpdateCallback] 用于一维拖动（例如水平或垂直拖动），则此偏移量只包含该方向上的增量（即另一方向上的坐标为零）。

如果构造函数中未指定，默认值为零。

### globalPosition

覆盖
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### kind

触发该事件的设备类型。

### localPosition

覆盖
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}

### primaryDelta

自上一次更新以来，指针在事件接收方坐标空间中沿主轴移动的距离。

如果 [GestureDragUpdateCallback] 用于一维拖动（例如水平或垂直拖动），则此值包含 [delta] 沿主轴（分别为水平或垂直方向）的分量。否则，如果 [GestureDragUpdateCallback] 用于二维拖动（例如平移），则此值为 null。

如果构造函数中未指定，默认值为 null。

### sourceTimeStamp

触发该拖动事件的源指针事件所记录的时间戳。

如果该事件是由无障碍功能等代理事件触发的，此值可能为 null。
