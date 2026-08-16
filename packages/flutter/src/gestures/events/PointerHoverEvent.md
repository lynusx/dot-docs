---
title: PointerHoverEvent
slug: PointerHoverEvent-class
---

该指针在未接触设备的情况下相对于设备发生了移动。

另请参阅：

- [PointerEnterEvent]，报告指针进入对象时的情况。
- [PointerExitEvent]，报告指针离开对象时的情况。
- [PointerMoveEvent]，报告指针在接触设备时的移动情况。
- [Listener.onPointerHover]，允许调用者在组件树中收到这些事件的通知。

## 构造函数

### new

```dart
const PointerHoverEvent({
  int viewId,
  Duration timeStamp,
  PointerDeviceKind kind,
  int pointer,
  int device,
  Offset position,
  Offset delta,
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
  bool synthesized,
  int embedderId,
})
```

创建一个指针悬停事件。
