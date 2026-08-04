---
title: RelativePositionedTransition
slug: RelativePositionedTransition-class
---

Animated version of [Positioned] which transitions the child's position based on the value of [rect] relative to a bounding box with the specified [size].

Only works if it's the child of a [Stack].

Here's an illustration of the [RelativePositionedTransition] widget, with it's [rect] animated by a [CurvedAnimation] set to [Curves.elasticInOut]:
{@animation 300 378 https://flutter.github.io/assets-for-api-docs/assets/widgets/relative_positioned_transition.mp4}

{@tool dartpad}
The following code implements the [RelativePositionedTransition] as seen in the video above:

** See code in examples/api/lib/widgets/transitions/relative_positioned_transition.0.dart **
{@end-tool}

See also:

- [PositionedTransition], a widget that animates its child from a start position to an end position over the lifetime of the animation.
- [AlignTransition], an animated version of an [Align] that animates its [Align.alignment] property.
- [ScaleTransition], a widget that animates the scale of a transformed widget.
- [SizeTransition], a widget that animates its own size and clips and aligns its child.
- [SlideTransition], a widget that animates the position of a widget relative to its normal position.

## 构造函数

### new

```dart
const RelativePositionedTransition({
  Key? key,
  required Animation<Rect?> rect,
  required Size size,
  required Widget child,
})
```

Create an animated version of [Positioned].

Each frame, the [Positioned] widget will be configured to represent the current value of the [rect] argument assuming that the stack has the given [size].

## 实例属性

### child
The widget below this widget in the tree.

{@macro flutter.widgets.ProxyWidget.child}

### rect
no setter
The animation that controls the child's size and position.

If the animation returns a null [Rect], the rect is assumed to be [Rect.zero].

See also:

- [size], which gets the size of the box that the [Positioned] widget's offsets are relative to.

### size
The [Positioned] widget's offsets are relative to a box of this size whose origin is 0,0.

