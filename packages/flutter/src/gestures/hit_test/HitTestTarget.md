---
title: HitTestTarget
slug: HitTestTarget-class
---

一个可以处理事件的对象。

如果该类型代表一个平台视图，则必须实现 [NativeHitTestTarget]。

## 实例方法

### handleEvent

```dart
void handleEvent(
  PointerEvent event,
  HitTestEntry<HitTestTarget> entry,
)
```

重写此方法以接收事件。
