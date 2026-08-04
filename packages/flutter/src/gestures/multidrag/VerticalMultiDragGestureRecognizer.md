---
title: VerticalMultiDragGestureRecognizer
slug: VerticalMultiDragGestureRecognizer-class
---

Recognizes movement in the vertical direction on a per-pointer basis.

In contrast to [VerticalDragGestureRecognizer], [VerticalMultiDragGestureRecognizer] watches each pointer separately, which means multiple drags can be recognized concurrently if multiple pointers are in contact with the screen.

See also:

- [VerticalDragGestureRecognizer], a gesture recognizer that just looks at vertical movement.
- [ImmediateMultiDragGestureRecognizer], a similar recognizer, but without the limitation that the drag must start vertically.
- [HorizontalMultiDragGestureRecognizer], which only recognizes drags that start horizontally.

## 构造函数

### new

```dart
VerticalMultiDragGestureRecognizer({
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter? allowedButtonsFilter,
})
```

Create a gesture recognizer for tracking multiple pointers at once but only if they first move vertically.

{@macro flutter.gestures.GestureRecognizer.supportedDevices}

