---
title: PointerPanZoomStartEvent
slug: PointerPanZoomStartEvent-class
---

此指针上开始了一次平移/缩放操作。

另请参阅：

- [Listener.onPointerPanZoomStart]，允许调用者在组件树中收到这些事件的通知。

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

创建一个指针平移/缩放开始事件。
