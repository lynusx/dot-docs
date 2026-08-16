---
title: PointerPanZoomUpdateEvent
slug: PointerPanZoomUpdateEvent-class
---

此指针上正在进行的平移/缩放操作已更新。

另请参阅：

- [Listener.onPointerPanZoomUpdate]，允许调用者在组件树中收到这些事件的通知。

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

创建一个指针平移/缩放更新事件。
