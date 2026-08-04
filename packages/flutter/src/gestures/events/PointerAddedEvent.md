---
title: PointerAddedEvent
slug: PointerAddedEvent-class
---

The device has started tracking the pointer.

For example, the pointer might be hovering above the device, having not yet made contact with the surface of the device.

## 构造函数

### new

```dart
const PointerAddedEvent({
  int viewId,
  Duration timeStamp,
  int pointer,
  PointerDeviceKind kind,
  int device,
  Offset position,
  bool obscured,
  double pressureMin,
  double pressureMax,
  double distance,
  double distanceMax,
  double radiusMin,
  double radiusMax,
  double orientation,
  double tilt,
  int embedderId,
})
```

Creates a pointer added event.

