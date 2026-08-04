---
title: PointerCancelEvent
slug: PointerCancelEvent-class
---

The input from the pointer is no longer directed towards this receiver.

See also:

- [Listener.onPointerCancel], which allows callers to be notified of these events in a widget tree.

## 构造函数

### new

```dart
const PointerCancelEvent({
  int viewId,
  Duration timeStamp,
  int pointer,
  PointerDeviceKind kind,
  int device,
  Offset position,
  int buttons,
  bool obscured,
  double pressureMin,
  double pressureMax,
  double distance,
  double distanceMax,
  double size,
  double radiusMajor,
  double radiusMinor,
  double radiusMin,
  double radiusMax,
  double orientation,
  double tilt,
  int embedderId,
})
```

Creates a pointer cancel event.

