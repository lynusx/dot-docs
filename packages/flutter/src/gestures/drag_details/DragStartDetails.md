---
title: DragStartDetails
slug: DragStartDetails-class
---

Details object for callbacks that use [GestureDragStartCallback].

See also:

- [DragGestureRecognizer.onStart], which uses [GestureDragStartCallback].
- [DragDownDetails], the details for [GestureDragDownCallback].
- [DragUpdateDetails], the details for [GestureDragUpdateCallback].
- [DragEndDetails], the details for [GestureDragEndCallback].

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

Creates details for a [GestureDragStartCallback].

## 实例属性

### globalPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### kind
The kind of the device that initiated the event.

### localPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}

### sourceTimeStamp
Recorded timestamp of the source pointer event that triggered the drag event.

Could be null if triggered from proxied events such as accessibility.

