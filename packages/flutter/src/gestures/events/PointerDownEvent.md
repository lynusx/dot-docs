---
title: PointerDownEvent
slug: PointerDownEvent-class
---

该指针已接触设备。

另请参阅：

- [Listener.onPointerDown]，允许调用者在组件树中收到这些事件的通知。

## 构造函数

### new

```dart
const PointerDownEvent({
  int viewId,
  Duration timeStamp,
  int pointer,
  PointerDeviceKind kind,
  int device,
  Offset position,
  int buttons = kPrimaryButton,
  bool obscured,
  double pressure,
  double pressureMin,
  double pressureMax,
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

创建一个指针按下事件。
