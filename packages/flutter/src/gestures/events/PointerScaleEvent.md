---
title: PointerScaleEvent
slug: PointerScaleEvent-class
---

该指针发出了一个缩放事件。

在浏览器中双指捏合缩放，就是会创建 [PointerScaleEvent] 的一个事件示例。

另请参阅：

- [Listener.onPointerSignal]，允许调用者在组件树中收到这些事件的通知。
- [PointerSignalResolver]，提供一种可选加入的机制，让参与其中的代理可以消除事件目标的歧义。

## 构造函数

### new

```dart
const PointerScaleEvent({
  int viewId,
  Duration timeStamp,
  PointerDeviceKind kind,
  int device,
  Offset position,
  int embedderId,
  double scale = 1.0,
})
```

创建一个指针缩放事件。
