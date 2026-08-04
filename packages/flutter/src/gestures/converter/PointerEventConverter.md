---
title: PointerEventConverter
slug: PointerEventConverter-class
---

Converts from engine pointer data to framework pointer events.

This takes [PointerDataPacket] objects, as received from the engine via [dart:ui.PlatformDispatcher.onPointerDataPacket], and converts them to [PointerEvent] objects.

## 静态方法

### expand

```dart
Iterable<PointerEvent> expand(
  Iterable<ui.PointerData> data,
  DevicePixelRatioGetter devicePixelRatioForView,
)
```

Expand the given packet of pointer data into a sequence of framework pointer events.

The `devicePixelRatioForView` is used to obtain the device pixel ratio for the view a particular event occurred in to convert its data from physical coordinates to logical pixels. See the discussion at [PointerEvent] for more details on the [PointerEvent] coordinate space.

