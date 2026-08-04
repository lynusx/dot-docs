---
title: PointerRemovedEvent
slug: PointerRemovedEvent-class
---

The device is no longer tracking the pointer.

For example, the pointer might have drifted out of the device's hover detection range or might have been disconnected from the system entirely.

## 构造函数

### new

```dart
const PointerRemovedEvent({
  int viewId,
  Duration timeStamp,
  int pointer,
  PointerDeviceKind kind,
  int device,
  Offset position,
  bool obscured,
  double pressureMin,
  double pressureMax,
  double distanceMax,
  double radiusMin,
  double radiusMax,
  PointerEvent? original,
  int embedderId,
})
```

Creates a pointer removed event.

