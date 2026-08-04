---
title: PointerMoveEvent
slug: PointerMoveEvent-class
---

The pointer has moved with respect to the device while the pointer is in contact with the device.

See also:

- [PointerHoverEvent], which reports movement while the pointer is not in contact with the device.
- [Listener.onPointerMove], which allows callers to be notified of these events in a widget tree.

## 构造函数

### new

```dart
const PointerMoveEvent({
  int viewId,
  Duration timeStamp,
  int pointer,
  PointerDeviceKind kind,
  int device,
  Offset position,
  Offset delta,
  int buttons = kPrimaryButton,
  bool obscured,
  double pressure,
  double pressureMin,
  double pressureMax,
  double distanceMax,
  double size,
  double radiusMajor,
  double radiusMinor,
  double radiusMin,
  double radiusMax,
  double orientation,
  double tilt,
  int platformData,
  bool synthesized,
  int embedderId,
})
```

Creates a pointer move event.

