---
title: PlatformViewRenderBox
slug: PlatformViewRenderBox-class
---

A render object for embedding a platform view.

[PlatformViewRenderBox] presents a platform view by adding a [PlatformViewLayer] layer, integrates it with the gesture arenas system and adds relevant semantic nodes to the semantics tree.

## 构造函数

### new

```dart
PlatformViewRenderBox({
  required PlatformViewController controller,
  required PlatformViewHitTestBehavior hitTestBehavior,
  required Set<Factory<OneSequenceGestureRecognizer>> gestureRecognizers,
})
```

Creating a render object for a [PlatformViewSurface].

## 实例属性

### controller
no setter
The controller for this render object.

### controller
Setting this value to a new value will result in a repaint.

## 实例方法

### updateGestureRecognizers

```dart
void updateGestureRecognizers(
  Set<Factory<OneSequenceGestureRecognizer>> gestureRecognizers,
)
```

{@template flutter.rendering.PlatformViewRenderBox.updateGestureRecognizers}
Updates which gestures should be forwarded to the platform view.

Gesture recognizers created by factories in this set participate in the gesture arena for each pointer that was put down on the render box. If any of the recognizers on this list wins the gesture arena, the entire pointer event sequence starting from the pointer down event will be dispatched to the Android view.

The `gestureRecognizers` property must not contain more than one factory with the same [Factory.type].

Setting a new set of gesture recognizer factories with the same [Factory.type]s as the current set has no effect, because the factories' constructors would have already been called with the previous set.
{@endtemplate}

Any active gesture arena the `PlatformView` participates in is rejected when the set of gesture recognizers is changed.

