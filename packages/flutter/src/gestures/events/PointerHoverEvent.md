---
title: PointerHoverEvent
slug: PointerHoverEvent-class
---

The pointer has moved with respect to the device while the pointer is not in contact with the device.

See also:

- [PointerEnterEvent], which reports when the pointer has entered an object.
- [PointerExitEvent], which reports when the pointer has left an object.
- [PointerMoveEvent], which reports movement while the pointer is in contact with the device.
- [Listener.onPointerHover], which allows callers to be notified of these events in a widget tree.

## 构造函数

### new

```dart
const PointerHoverEvent({
  int viewId,
  Duration timeStamp,
  PointerDeviceKind kind,
  int pointer,
  int device,
  Offset position,
  Offset delta,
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
  bool synthesized,
  int embedderId,
})
```

Creates a pointer hover event.

