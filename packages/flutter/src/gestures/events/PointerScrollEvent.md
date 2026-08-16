---
title: PointerScrollEvent
slug: PointerScrollEvent-class
---

该指针发出了一个滚动事件。

滚动鼠标滚轮，就是会创建 [PointerScrollEvent] 的一个事件示例。

另请参阅：

- [Listener.onPointerSignal]，允许调用者在组件树中收到这些事件的通知。
- [PointerSignalResolver]，提供一种可选加入的机制，让参与其中的代理可以消除事件目标的歧义。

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

创建一个指针滚动事件。
