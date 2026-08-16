---
title: DragEndDetails
slug: DragEndDetails-class
---

供使用 [GestureDragEndCallback] 的回调使用的详情对象。

另请参阅：

- [DragGestureRecognizer.onEnd]，使用 [GestureDragEndCallback]。
- [DragDownDetails]，[GestureDragDownCallback] 所用的详情对象。
- [DragStartDetails]，[GestureDragStartCallback] 所用的详情对象。
- [DragUpdateDetails]，[GestureDragUpdateCallback] 所用的详情对象。

## 构造函数

### new

```dart
DragEndDetails({
  Offset globalPosition = Offset.zero,
  Offset? localPosition,
  Velocity velocity = Velocity.zero,
  double? primaryVelocity,
})
```

为 [GestureDragEndCallback] 创建详情对象。

如果 [primaryVelocity] 非 null，其值必须与 `velocity.pixelsPerSecond` 的某一坐标分量相匹配，且另一个坐标分量必须为零。

## 实例属性

### globalPosition

覆盖
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### localPosition

覆盖
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}

### primaryVelocity

指针在停止接触屏幕时，沿主轴移动的速度，单位为逻辑像素/秒。

如果 [GestureDragEndCallback] 用于一维拖动（例如水平或垂直拖动），则此值包含 [velocity] 沿主轴（分别为水平或垂直方向）的分量。否则，如果 [GestureDragEndCallback] 用于二维拖动（例如平移），则此值为 null。

如果构造函数中未指定，默认值为 null。

### velocity

指针在停止接触屏幕时的移动速度。

如果构造函数中未指定，默认值为零。
