---
title: Listener
slug: Listener-class
---

A widget that calls callbacks in response to common pointer events.

It listens to events that can construct gestures, such as when the pointer is pressed, moved, then released or canceled.

It does not listen to events that are exclusive to mouse, such as when the mouse enters, exits or hovers a region without pressing any buttons. For these events, use [MouseRegion].

Rather than listening for raw pointer events, consider listening for higher-level gestures using [GestureDetector].

## Layout behavior

_See [BoxConstraints] for an introduction to box layout models._

If it has a child, this widget defers to the child for sizing behavior. If it does not have a child, it grows to fit the parent instead.

{@tool dartpad}
This example makes a [Container] react to being touched, showing a count of the number of pointer downs and ups.

** See code in examples/api/lib/widgets/basic/listener.0.dart **
{@end-tool}

## 构造函数

### new

```dart
const Listener({
  Key? key,
  PointerDownEventListener? onPointerDown,
  PointerMoveEventListener? onPointerMove,
  PointerUpEventListener? onPointerUp,
  PointerHoverEventListener? onPointerHover,
  PointerCancelEventListener? onPointerCancel,
  PointerPanZoomStartEventListener? onPointerPanZoomStart,
  PointerPanZoomUpdateEventListener? onPointerPanZoomUpdate,
  PointerPanZoomEndEventListener? onPointerPanZoomEnd,
  PointerSignalEventListener? onPointerSignal,
  HitTestBehavior behavior = HitTestBehavior.deferToChild,
  Widget? child,
})
```

Creates a widget that forwards point events to callbacks.

The [behavior] argument defaults to [HitTestBehavior.deferToChild].

## 实例属性

### behavior
How to behave during hit testing.

### onPointerCancel
Called when the input from a pointer that triggered an [onPointerDown] is no longer directed towards this receiver.

### onPointerDown
Called when a pointer comes into contact with the screen (for touch pointers), or has its button pressed (for mouse pointers) at this widget's location.

### onPointerHover
Called when a pointer that has not triggered an [onPointerDown] changes position.

This is only fired for pointers which report their location when not down (e.g. mouse pointers, but not most touch pointers).

### onPointerMove
Called when a pointer that triggered an [onPointerDown] changes position.

### onPointerPanZoomEnd
Called when a pan/zoom finishes.

### onPointerPanZoomStart
Called when a pan/zoom begins such as from a trackpad gesture.

### onPointerPanZoomUpdate
Called when a pan/zoom is updated.

### onPointerSignal
Called when a pointer signal occurs over this object.

See also:

- [PointerSignalEvent], which goes into more detail on pointer signal events.

### onPointerUp
Called when a pointer that triggered an [onPointerDown] is no longer in contact with the screen.

