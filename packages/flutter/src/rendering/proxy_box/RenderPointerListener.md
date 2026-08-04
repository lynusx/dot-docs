---
title: RenderPointerListener
slug: RenderPointerListener-class
---

Calls callbacks in response to common pointer events.

It responds to events that can construct gestures, such as when the pointer is pointer is pressed and moved, and then released or canceled.

It does not respond to events that are exclusive to mouse, such as when the mouse enters and exits a region without pressing any buttons. For these events, use [RenderMouseRegion].

If it has a child, defers to the child for sizing behavior.

If it does not have a child, grows to fit the parent-provided constraints.

## 构造函数

### new

```dart
RenderPointerListener({
  PointerDownEventListener? onPointerDown,
  PointerMoveEventListener? onPointerMove,
  PointerUpEventListener? onPointerUp,
  PointerHoverEventListener? onPointerHover,
  PointerCancelEventListener? onPointerCancel,
  PointerPanZoomStartEventListener? onPointerPanZoomStart,
  PointerPanZoomUpdateEventListener? onPointerPanZoomUpdate,
  PointerPanZoomEndEventListener? onPointerPanZoomEnd,
  PointerSignalEventListener? onPointerSignal,
  HitTestBehavior behavior,
  RenderBox? child,
})
```

Creates a render object that forwards pointer events to callbacks.

The [behavior] argument defaults to [HitTestBehavior.deferToChild].

## 实例属性

### onPointerCancel
Called when the input from a pointer that triggered an [onPointerDown] is no longer directed towards this receiver.

### onPointerDown
Called when a pointer comes into contact with the screen (for touch pointers), or has its button pressed (for mouse pointers) at this widget's location.

### onPointerHover
Called when a pointer that has not an [onPointerDown] changes position.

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

### onPointerUp
Called when a pointer that triggered an [onPointerDown] is no longer in contact with the screen.

