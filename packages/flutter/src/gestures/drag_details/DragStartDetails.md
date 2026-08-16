---
title: DragStartDetails
slug: DragStartDetails-class
---

供使用 [GestureDragStartCallback] 的回调使用的详情对象。

另请参阅：

- [DragGestureRecognizer.onStart]，使用 [GestureDragStartCallback]。
- [DragDownDetails]，[GestureDragDownCallback] 所用的详情对象。
- [DragUpdateDetails]，[GestureDragUpdateCallback] 所用的详情对象。
- [DragEndDetails]，[GestureDragEndCallback] 所用的详情对象。

## 构造函数

### new

```dart
DragStartDetails({
  Offset globalPosition = Offset.zero,
  Offset? localPosition,
  Duration? sourceTimeStamp,
  PointerDeviceKind? kind,
})
```

为 [GestureDragStartCallback] 创建详情对象。

## 实例属性

### globalPosition

覆盖
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### kind

触发该事件的设备类型。

### localPosition

覆盖
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}

### sourceTimeStamp

触发该拖动事件的源指针事件所记录的时间戳。

如果该事件是由无障碍功能等代理事件触发的，此值可能为 null。
