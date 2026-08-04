---
title: PointerUpEvent
slug: PointerUpEvent-class
---

The pointer has stopped making contact with the device.

See also:

- [Listener.onPointerUp], which allows callers to be notified of these events in a widget tree.

## 构造函数

### new

```dart
const PointerUpEvent({
  int viewId,
  Duration timeStamp,
  int pointer,
  PointerDeviceKind kind,
  int device,
  Offset position,
  int buttons,
  bool obscured,
  double pressure = 0.0,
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

Creates a pointer up event.

