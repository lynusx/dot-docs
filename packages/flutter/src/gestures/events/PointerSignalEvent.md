---
title: PointerSignalEvent
slug: PointerSignalEvent-class
---

对应某个离散指针信号的事件。

指针信号是源自指针、但不会改变指针自身状态的事件，它们是离散的，不需要在一系列事件的上下文中进行解读。

另请参阅：

- [Listener.onPointerSignal]，允许调用者在组件树中收到这些事件的通知。
- [PointerSignalResolver]，提供一种可选加入的机制，让参与其中的代理可以消除事件目标的歧义。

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

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。
