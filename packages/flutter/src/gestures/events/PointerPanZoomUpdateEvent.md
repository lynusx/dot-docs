---
title: PointerPanZoomUpdateEvent
slug: PointerPanZoomUpdateEvent-class
---

The active pan/zoom on this pointer has updated.

See also:

- [Listener.onPointerPanZoomUpdate], which allows callers to be notified of these events in a widget tree.

## 构造函数

### new

```dart
const PointerPanZoomUpdateEvent({
  int viewId,
  Duration timeStamp,
  int device,
  int pointer,
  Offset position,
  int embedderId,
  Offset pan = Offset.zero,
  Offset panDelta = Offset.zero,
  double scale = 1.0,
  double rotation = 0.0,
  bool synthesized,
})
```

Creates a pointer pan/zoom update event.

