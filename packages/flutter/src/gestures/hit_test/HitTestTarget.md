---
title: HitTestTarget
slug: HitTestTarget-class
---

An object that can handle events.

The type must implement [NativeHitTestTarget] if it represents a platform view.

## 实例方法

### handleEvent

```dart
void handleEvent(
  PointerEvent event,
  HitTestEntry<HitTestTarget> entry,
)
```

Override this method to receive events.

