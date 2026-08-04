---
title: PointerScaleEvent
slug: PointerScaleEvent-class
---

The pointer issued a scale event.

Pinching-to-zoom in the browser is an example of an event that would create a [PointerScaleEvent].

See also:

- [Listener.onPointerSignal], which allows callers to be notified of these events in a widget tree.
- [PointerSignalResolver], which provides an opt-in mechanism whereby participating agents may disambiguate an event's target.

## 构造函数

### new

```dart
const PointerScaleEvent({
  int viewId,
  Duration timeStamp,
  PointerDeviceKind kind,
  int device,
  Offset position,
  int embedderId,
  double scale = 1.0,
})
```

Creates a pointer scale event.

