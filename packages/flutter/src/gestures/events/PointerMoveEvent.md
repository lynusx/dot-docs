---
title: PointerMoveEvent
slug: PointerMoveEvent-class
---

该指针在接触设备的情况下相对于设备发生了移动。

另请参阅：

- [PointerHoverEvent]，报告指针在未接触设备时的移动情况。
- [Listener.onPointerMove]，允许调用者在组件树中收到这些事件的通知。

## 构造函数

### new

```dart
const PointerMoveEvent({
  int viewId,
  Duration timeStamp,
  int pointer,
  PointerDeviceKind kind,
  int device,
  Offset position,
  Offset delta,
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
  int platformData,
  bool synthesized,
  int embedderId,
})
```

创建一个指针移动事件。
