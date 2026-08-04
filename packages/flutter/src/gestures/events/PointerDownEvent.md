---
title: PointerDownEvent
slug: PointerDownEvent-class
---

The pointer has made contact with the device.

See also:

- [Listener.onPointerDown], which allows callers to be notified of these events in a widget tree.

## 构造函数

### new

```dart
const PointerDownEvent({
  int viewId,
  Duration timeStamp,
  int pointer,
  PointerDeviceKind kind,
  int device,
  Offset position,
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
  int embedderId,
})
```

Creates a pointer down event.

