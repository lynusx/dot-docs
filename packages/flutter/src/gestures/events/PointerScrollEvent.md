---
title: PointerScrollEvent
slug: PointerScrollEvent-class
---

The pointer issued a scroll event.

Scrolling the scroll wheel on a mouse is an example of an event that would create a [PointerScrollEvent].

See also:

- [Listener.onPointerSignal], which allows callers to be notified of these events in a widget tree.
- [PointerSignalResolver], which provides an opt-in mechanism whereby participating agents may disambiguate an event's target.

## 构造函数

### new

```dart
const PointerScrollEvent({
  int viewId,
  Duration timeStamp,
  PointerDeviceKind kind,
  int device,
  Offset position,
  Offset scrollDelta = Offset.zero,
  int embedderId,
  RespondPointerEventCallback? onRespond,
})
```

Creates a pointer scroll event.

