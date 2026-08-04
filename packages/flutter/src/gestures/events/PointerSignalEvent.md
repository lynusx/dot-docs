---
title: PointerSignalEvent
slug: PointerSignalEvent-class
---

An event that corresponds to a discrete pointer signal.

Pointer signals are events that originate from the pointer but don't change the state of the pointer itself, and are discrete rather than needing to be interpreted in the context of a series of events.

See also:

- [Listener.onPointerSignal], which allows callers to be notified of these events in a widget tree.
- [PointerSignalResolver], which provides an opt-in mechanism whereby participating agents may disambiguate an event's target.

## 构造函数

### new

```dart
const PointerSignalEvent({
  int viewId,
  Duration timeStamp,
  int pointer,
  PointerDeviceKind kind = PointerDeviceKind.mouse,
  int device,
  Offset position,
  int embedderId,
})
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

