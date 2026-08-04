---
title: TapMoveDetails
slug: TapMoveDetails-class
---

Details object for callbacks that use [GestureTapMoveCallback].

See also:

- [GestureDetector.onTapMove], which receives this information.
- [TapGestureRecognizer], which passes this information to one of its callbacks.

## 构造函数

### new

```dart
TapMoveDetails({
  required PointerDeviceKind kind,
  Offset globalPosition = Offset.zero,
  Offset delta = Offset.zero,
  Offset? localPosition,
})
```

Creates a [TapMoveDetails] data object.

## 实例属性

### delta
The amount the pointer has moved in the coordinate space of the event receiver since the previous update.

### globalPosition
The global position at which the pointer contacted the screen.

### kind
The kind of the device that initiated the event.

### localPosition
The local position at which the pointer contacted the screen.

