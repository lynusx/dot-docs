---
title: PointerPanZoomStartEvent
slug: PointerPanZoomStartEvent-class
---

A pan/zoom has begun on this pointer.

See also:

- [Listener.onPointerPanZoomStart], which allows callers to be notified of these events in a widget tree.

## 构造函数

### new

```dart
const PointerPanZoomStartEvent({
  int viewId,
  Duration timeStamp,
  int device,
  int pointer,
  Offset position,
  int embedderId,
  bool synthesized,
})
```

Creates a pointer pan/zoom start event.

