---
title: RenderAnimatedSize
slug: RenderAnimatedSize-class
---

A render object that animates its size to its child's size over a given [duration] and with a given [curve]. If the child's size itself animates (i.e. if it changes size two frames in a row, as opposed to abruptly changing size in one frame then remaining that size in subsequent frames), this render object sizes itself to fit the child instead of animating itself.

When the child overflows the current animated size of this render object, it is clipped.

## 构造函数

### new

```dart
RenderAnimatedSize({
  required TickerProvider vsync,
  required Duration duration,
  Duration? reverseDuration,
  Curve curve = Curves.linear,
  AlignmentGeometry alignment,
  TextDirection? textDirection,
  RenderBox? child,
  Clip clipBehavior = Clip.hardEdge,
  VoidCallback? onEnd,
})
```

Creates a render object that animates its size to match its child. The [duration] and [curve] arguments define the animation.

The [alignment] argument is used to align the child when the parent is not (yet) the same size as the child.

The [duration] is required.

The [vsync] should specify a [TickerProvider] for the animation controller.

The arguments [duration], [curve], [alignment], and [vsync] must not be null.

## 实例属性

### clipBehavior
no setter
{@macro flutter.material.Material.clipBehavior}

Defaults to [Clip.hardEdge].

### curve
no setter
The curve of the animation.

### debugAnimation
no setter
When asserts are enabled, returns the animation that drives the resizing.

Otherwise, returns null.

This getter is intended for use in framework unit tests. Applications must not depend on its value.

### debugController
no setter
When asserts are enabled, returns the animation controller that is used to drive the resizing.

Otherwise, returns null.

This getter is intended for use in framework unit tests. Applications must not depend on its value.

### duration
no setter
The duration of the animation.

### isAnimating
no setter
Whether the size is being currently animated towards the child's size.

See [RenderAnimatedSizeState] for situations when we may not be animating the size.

### onEnd
no setter
Called every time an animation completes.

This can be useful to trigger additional actions (e.g. another animation) at the end of the current animation.

### reverseDuration
no setter
The duration of the animation when running in reverse.

### state
no setter
The state this size animation is in.

See [RenderAnimatedSizeState] for possible states.

### vsync
no setter
The [TickerProvider] for the [AnimationController] that runs the animation.

