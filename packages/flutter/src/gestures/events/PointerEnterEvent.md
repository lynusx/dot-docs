---
title: PointerEnterEvent
slug: PointerEnterEvent-class
---

该指针相对于设备发生了移动（无论是否与设备接触），并进入了一个目标对象。

另请参阅：

- [PointerHoverEvent]，报告指针在对象内部移动时的情况。
- [PointerExitEvent]，报告指针离开对象时的情况。
- [PointerMoveEvent]，报告指针在接触设备时的移动情况。
- [MouseRegion.onEnter]，允许调用者在组件树中收到这些事件的通知。

## 构造函数

### new

```dart
const PointerEnterEvent({
  int viewId,
  Duration timeStamp,
  int pointer,
  PointerDeviceKind kind,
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
  bool down,
  bool synthesized,
  int embedderId,
})
```

创建一个指针进入事件。

### fromMouseEvent

```dart
PointerEnterEvent.fromMouseEvent(PointerEvent event)
```

根据 [PointerEvent] 创建一个进入事件。

[MouseTracker] 使用此方法合成进入事件。
