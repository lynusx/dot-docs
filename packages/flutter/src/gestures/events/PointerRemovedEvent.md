---
title: PointerRemovedEvent
slug: PointerRemovedEvent-class
---

设备已不再追踪该指针。

例如，该指针可能已漂移出设备的悬停检测范围，或已完全与系统断开连接。

## 构造函数

### new

```dart
const PointerRemovedEvent({
  int viewId,
  Duration timeStamp,
  int pointer,
  PointerDeviceKind kind,
  int device,
  Offset position,
  bool obscured,
  double pressureMin,
  double pressureMax,
  double distanceMax,
  double radiusMin,
  double radiusMax,
  PointerEvent? original,
  int embedderId,
})
```

创建一个指针移除事件。
