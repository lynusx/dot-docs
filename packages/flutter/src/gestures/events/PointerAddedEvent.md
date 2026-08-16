---
title: PointerAddedEvent
slug: PointerAddedEvent-class
---

设备已开始追踪该指针。

例如，该指针可能正悬停在设备上方，尚未接触设备表面。

## 构造函数

### new

```dart
const PointerAddedEvent({
  int viewId,
  Duration timeStamp,
  int pointer,
  PointerDeviceKind kind,
  int device,
  Offset position,
  bool obscured,
  double pressureMin,
  double pressureMax,
  double distance,
  double distanceMax,
  double radiusMin,
  double radiusMax,
  double orientation,
  double tilt,
  int embedderId,
})
```

创建一个指针添加事件。
