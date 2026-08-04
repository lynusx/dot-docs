---
title: TextSelectionGestureDetector
slug: TextSelectionGestureDetector-class
---

A gesture detector to respond to non-exclusive event chains for a text field.

An ordinary [GestureDetector] configured to handle events like tap and double tap will only recognize one or the other. This widget detects both: the first tap and then any subsequent taps that occurs within a time limit after the first.

See also:

- [TextField], a Material text field which uses this gesture detector.
- [CupertinoTextField], a Cupertino text field which uses this gesture detector.

## 构造函数

### new

```dart
const TextSelectionGestureDetector({
  Key? key,
  VoidCallback? onTapTrackStart,
  VoidCallback? onTapTrackReset,
  GestureTapDragDownCallback? onTapDown,
  GestureForcePressStartCallback? onForcePressStart,
  GestureForcePressEndCallback? onForcePressEnd,
  GestureTapCallback? onSecondaryTap,
  GestureTapDownCallback? onSecondaryTapDown,
  GestureTapDragUpCallback? onSingleTapUp,
  GestureCancelCallback? onSingleTapCancel,
  GestureTapCallback? onUserTap,
  GestureLongPressStartCallback? onSingleLongTapStart,
  GestureLongPressMoveUpdateCallback? onSingleLongTapMoveUpdate,
  GestureLongPressEndCallback? onSingleLongTapEnd,
  GestureLongPressCancelCallback? onSingleLongTapCancel,
  GestureTapDragDownCallback? onDoubleTapDown,
  GestureTapDragDownCallback? onTripleTapDown,
  GestureTapDragStartCallback? onDragSelectionStart,
  GestureTapDragUpdateCallback? onDragSelectionUpdate,
  GestureTapDragEndCallback? onDragSelectionEnd,
  bool onUserTapAlwaysCalled = false,
  HitTestBehavior? behavior,
  required Widget child,
})
```

Create a [TextSelectionGestureDetector].

Multiple callbacks can be called for one sequence of input gesture.

## 实例属性

### behavior
How this gesture detector should behave during hit testing.

This defaults to [HitTestBehavior.deferToChild].

### child
Child below this widget.

### onDoubleTapDown
Called after a momentary hold or a short tap that is close in space and time (within [kDoubleTapTimeout]) to a previous short tap.

### onDragSelectionEnd
Called when a mouse that was previously dragging is released.

### onDragSelectionStart
Called when a mouse starts dragging to select text.

### onDragSelectionUpdate
Called repeatedly as a mouse moves while dragging.

### onForcePressEnd
Called when a pointer that had previously triggered [onForcePressStart] is lifted off the screen.

### onForcePressStart
Called when a pointer has tapped down and the force of the pointer has just become greater than [ForcePressGestureRecognizer.startPressure].

### onSecondaryTap
Called for a tap event with the secondary mouse button.

### onSecondaryTapDown
Called for a tap down event with the secondary mouse button.

### onSingleLongTapCancel
Called after [onSingleLongTapStart] when the pointer is canceled.

### onSingleLongTapEnd
Called after [onSingleLongTapStart] when the pointer is lifted.

### onSingleLongTapMoveUpdate
Called after [onSingleLongTapStart] when the pointer is dragged.

### onSingleLongTapStart
Called for a single long tap that's sustained for longer than [kLongPressTimeout] but not necessarily lifted. Not called for a double-tap-hold, which calls [onDoubleTapDown] instead.

### onSingleTapCancel
Called for each touch that becomes recognized as a gesture that is not a short tap, such as a long tap or drag. It is called at the moment when another gesture from the touch is recognized.

### onSingleTapUp
Called for the first tap in a series of taps, consecutive taps do not call this method.

For example, if the detector was configured with [onTapDown] and [onDoubleTapDown], three quick taps would be recognized as a single tap down, followed by a tap up, then a double tap down, followed by a single tap down.

### onTapDown
Called for every tap down including every tap down that's part of a double click or a long press, except touches that include enough movement to not qualify as taps (e.g. pans and flings).

### onTapTrackReset
{@template flutter.gestures.selectionrecognizers.TextSelectionGestureDetector.onTapTrackReset}
Callback used to indicate that a tap tracking has been reset which happens on the next [PointerDownEvent] after the timer between two taps elapses, the recognizer loses the arena, the gesture is cancelled or the recognizer is disposed of.
{@endtemplate}

### onTapTrackStart
{@template flutter.gestures.selectionrecognizers.TextSelectionGestureDetector.onTapTrackStart}
Callback used to indicate that a tap tracking has started upon a [PointerDownEvent].
{@endtemplate}

### onTripleTapDown
Called after a momentary hold or a short tap that is close in space and time (within [kDoubleTapTimeout]) to a previous double-tap.

### onUserTap
Called for the first tap in a series of taps when [onUserTapAlwaysCalled] is disabled, which is the default behavior.

When [onUserTapAlwaysCalled] is enabled, this is called for every tap, including consecutive taps.

### onUserTapAlwaysCalled
Whether [onUserTap] will be called for all taps including consecutive taps.

Defaults to false, so [onUserTap] is only called for each distinct tap.

