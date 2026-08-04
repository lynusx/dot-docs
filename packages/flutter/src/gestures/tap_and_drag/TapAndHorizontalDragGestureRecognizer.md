---
title: TapAndHorizontalDragGestureRecognizer
slug: TapAndHorizontalDragGestureRecognizer-class
---

Recognizes taps along with movement in the horizontal direction.

Before this recognizer has won the arena for the primary pointer being tracked, it will only accept a drag on the horizontal axis. If a drag is detected after this recognizer has won the arena then it will accept a drag on any axis.

See also:

- [BaseTapAndDragGestureRecognizer], for the class that provides the main implementation details of this recognizer.
- [TapAndPanGestureRecognizer], for a similar recognizer that accepts a drag on any axis regardless if the recognizer has won the arena for the primary pointer being tracked.
- [HorizontalDragGestureRecognizer], for a similar recognizer that only recognizes horizontal movement.

## 构造函数

### new

```dart
TapAndHorizontalDragGestureRecognizer({
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
})
```

Create a gesture recognizer for interactions in the horizontal axis.

{@macro flutter.gestures.GestureRecognizer.supportedDevices}

