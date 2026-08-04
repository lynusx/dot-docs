---
title: RenderMouseRegion
slug: RenderMouseRegion-class
---

Calls callbacks in response to pointer events that are exclusive to mice.

It responds to events that are related to hovering, i.e. when the mouse enters, exits (with or without pressing buttons), or moves over a region without pressing buttons.

It does not respond to common events that construct gestures, such as when the pointer is pressed, moved, then released or canceled. For these events, use [RenderPointerListener].

If it has a child, it defers to the child for sizing behavior.

If it does not have a child, it grows to fit the parent-provided constraints.

See also:

- [MouseRegion], a widget that listens to hover events using [RenderMouseRegion].

## 构造函数

### new

```dart
RenderMouseRegion({
  PointerEnterEventListener? onEnter,
  PointerHoverEventListener? onHover,
  PointerExitEventListener? onExit,
  MouseCursor cursor = MouseCursor.defer,
  bool validForMouseTracker = true,
  bool opaque = true,
  RenderBox? child,
  HitTestBehavior? hitTestBehavior = HitTestBehavior.opaque,
})
```

Creates a render object that forwards pointer events to callbacks.

All parameters are optional. By default this method creates an opaque mouse region with no callbacks and cursor being [MouseCursor.defer].

## 实例属性

### hitTestBehavior
no setter
How to behave during hit testing.

This defaults to [HitTestBehavior.opaque] if null.

### onHover
Triggered when a pointer has moved onto or within the region without buttons pressed.

This callback is not triggered by the movement of the object.

### opaque
no setter
Whether this object should prevent [RenderMouseRegion]s visually behind it from detecting the pointer, thus affecting how their [onHover], [onEnter], and [onExit] behave.

If [opaque] is true, this object will absorb the mouse pointer and prevent this object's siblings (or any other objects that are not ancestors or descendants of this object) from detecting the mouse pointer even when the pointer is within their areas.

If [opaque] is false, this object will not affect how [RenderMouseRegion]s behind it behave, which will detect the mouse pointer as long as the pointer is within their areas.

This defaults to true.

