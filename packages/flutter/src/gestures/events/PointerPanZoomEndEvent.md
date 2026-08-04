---
title: PointerPanZoomEndEvent
slug: PointerPanZoomEndEvent-class
---

The pan/zoom on this pointer has ended.

See also:

- [Listener.onPointerPanZoomEnd], which allows callers to be notified of these events in a widget tree.

## 构造函数

### new

```dart
const PointerPanZoomEndEvent({
  int viewId,
  Duration timeStamp,
  int device,
  int pointer,
  Offset position,
  int embedderId,
  bool synthesized,
})
```

Creates a pointer pan/zoom end event.

