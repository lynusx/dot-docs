---
title: PointerScrollInertiaCancelEvent
slug: PointerScrollInertiaCancelEvent-class
---

The pointer issued a scroll-inertia cancel event.

Touching the trackpad immediately after a scroll is an example of an event that would create a [PointerScrollInertiaCancelEvent].

See also:

- [Listener.onPointerSignal], which allows callers to be notified of these events in a widget tree.
- [PointerSignalResolver], which provides an opt-in mechanism whereby participating agents may disambiguate an event's target.

## 构造函数

### new

```dart
const PointerScrollInertiaCancelEvent({
  int viewId,
  Duration timeStamp,
  PointerDeviceKind kind,
  int device,
  Offset position,
  int embedderId,
})
```

Creates a pointer scroll-inertia cancel event.

