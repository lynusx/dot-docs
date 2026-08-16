---
title: PointerPanZoomEndEvent
slug: PointerPanZoomEndEvent-class
---

此指针上的平移/缩放操作已结束。

另请参阅：

- [Listener.onPointerPanZoomEnd]，允许调用者在组件树中收到这些事件的通知。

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

创建一个指针平移/缩放结束事件。
