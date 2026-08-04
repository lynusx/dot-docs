---
title: PointerEnterEvent
slug: PointerEnterEvent-class
---

The pointer has moved with respect to the device while the pointer is or is not in contact with the device, and it has entered a target object.

See also:

- [PointerHoverEvent], which reports when the pointer has moved while within an object.
- [PointerExitEvent], which reports when the pointer has left an object.
- [PointerMoveEvent], which reports movement while the pointer is in contact with the device.
- [MouseRegion.onEnter], which allows callers to be notified of these events in a widget tree.

## 构造函数

### new

```dart
const PointerEnterEvent({
  int viewId,
  Duration timeStamp,
  int pointer,
  PointerDeviceKind kind,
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

Creates a pointer enter event.

### fromMouseEvent

```dart
PointerEnterEvent.fromMouseEvent(PointerEvent event)
```

Creates an enter event from a [PointerEvent].

This is used by the [MouseTracker] to synthesize enter events.

