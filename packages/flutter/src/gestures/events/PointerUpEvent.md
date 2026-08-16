---
title: PointerUpEvent
slug: PointerUpEvent-class
---

该指针已停止接触设备。

另请参阅：

- [Listener.onPointerUp]，允许调用者在组件树中收到这些事件的通知。

## 构造函数

### new

```dart
const PointerUpEvent({
  int viewId,
  Duration timeStamp,
  int pointer,
  PointerDeviceKind kind,
  int device,
  Offset position,
  int buttons,
  bool obscured,
  double pressure = 0.0,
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

创建一个指针抬起事件。
