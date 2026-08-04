---
title: TapAndPanGestureRecognizer
slug: TapAndPanGestureRecognizer-class
---

{@template flutter.gestures.selectionrecognizers.TapAndPanGestureRecognizer}
Recognizes taps along with both horizontal and vertical movement.

This recognizer will accept a drag on any axis, regardless if it has won the arena for the primary pointer being tracked.

See also:

- [BaseTapAndDragGestureRecognizer], for the class that provides the main implementation details of this recognizer.
- [TapAndHorizontalDragGestureRecognizer], for a similar recognizer that only accepts horizontal drags before it has won the arena for the primary pointer being tracked.
- [PanGestureRecognizer], for a similar recognizer that only recognizes movement.
{@endtemplate}

## 构造函数

### new

```dart
TapAndPanGestureRecognizer({
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
})
```

Create a gesture recognizer for interactions on a plane.

