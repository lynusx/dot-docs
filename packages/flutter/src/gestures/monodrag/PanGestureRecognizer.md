---
title: PanGestureRecognizer
slug: PanGestureRecognizer-class
---

Recognizes movement both horizontally and vertically.

See also:

- [ImmediateMultiDragGestureRecognizer], for a similar recognizer that tracks each touch point independently.
- [DelayedMultiDragGestureRecognizer], for a similar recognizer that tracks each touch point independently, but that doesn't start until some time has passed.

## 构造函数

### new

```dart
PanGestureRecognizer({
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter allowedButtonsFilter,
})
```

Create a gesture recognizer for tracking movement on a plane.

