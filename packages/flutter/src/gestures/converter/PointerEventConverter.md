---
title: PointerEventConverter
slug: PointerEventConverter-class
---

将引擎的指针数据转换为框架的指针事件。

此方法接收通过 [dart:ui.PlatformDispatcher.onPointerDataPacket] 从引擎收到的 [PointerDataPacket] 对象，并将其转换为 [PointerEvent] 对象。

## 静态方法

### expand

```dart
Iterable<PointerEvent> expand(
  Iterable<ui.PointerData> data,
  DevicePixelRatioGetter devicePixelRatioForView,
)
```

将给定的指针数据包展开为一系列框架指针事件。

`devicePixelRatioForView` 用于获取特定事件发生所在视图的设备像素比，以便将其数据从物理坐标转换为逻辑像素。有关 [PointerEvent] 坐标空间的更多细节，请参阅 [PointerEvent] 处的讨论。
