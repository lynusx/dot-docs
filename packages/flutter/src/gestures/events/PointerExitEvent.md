---
title: PointerExitEvent
slug: PointerExitEvent-class
---

The pointer has moved with respect to the device while the pointer is or is not in contact with the device, and exited a target object.

See also:

- [PointerHoverEvent], which reports when the pointer has moved while within an object.
- [PointerEnterEvent], which reports when the pointer has entered an object.
- [PointerMoveEvent], which reports movement while the pointer is in contact with the device.
- [MouseRegion.onExit], which allows callers to be notified of these events in a widget tree.

## 构造函数

### new

```dart
const PointerExitEvent({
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
  bool down,
  bool synthesized,
  int embedderId,
})
```

Creates a pointer exit event.

### fromMouseEvent

```dart
PointerExitEvent.fromMouseEvent(PointerEvent event)
```

Creates an exit event from a [PointerEvent].

This is used by the [MouseTracker] to synthesize exit events.

