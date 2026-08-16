---
title: PointerCancelEvent
slug: PointerCancelEvent-class
---

该指针的输入不再指向此接收者。

另请参阅：

- [Listener.onPointerCancel]，允许调用者在组件树中收到这些事件的通知。

## 构造函数

### new

```dart
const PointerCancelEvent({
  int viewId,
  Duration timeStamp,
  int pointer,
  PointerDeviceKind kind,
  int device,
  Offset position,
  int buttons,
  bool obscured,
  double pressureMin,
  double pressureMax,
  double distance,
  double distanceMax,
  double size,
  double radiusMajor,
  double radiusMinor,
  double radiusMin,
  double radiusMax,
  double orientation,
  double tilt,
  int embedderId,
})
```

创建一个指针取消事件。
