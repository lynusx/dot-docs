---
title: AlignTransition
slug: AlignTransition-class
---

Animated version of an [Align] that animates its [Align.alignment] property.

Here's an illustration of the [DecoratedBoxTransition] widget, with it's [DecoratedBoxTransition.decoration] animated by a [CurvedAnimation] set to [Curves.decelerate]:

{@animation 300 378 https://flutter.github.io/assets-for-api-docs/assets/widgets/align_transition.mp4}

{@tool dartpad}
The following code implements the [AlignTransition] as seen in the video above:

** See code in examples/api/lib/widgets/transitions/align_transition.0.dart **
{@end-tool}

See also:

- [AnimatedAlign], which animates changes to the [alignment] without taking an explicit [Animation] argument.
- [PositionedTransition], a widget that animates its child from a start position to an end position over the lifetime of the animation.
- [RelativePositionedTransition], a widget that transitions its child's position based on the value of a rectangle relative to a bounding box.
- [SizeTransition], a widget that animates its own size and clips and aligns its child.
- [SlideTransition], a widget that animates the position of a widget relative to its normal position.

## 构造函数

### new

```dart
const AlignTransition({
  Key? key,
  required Animation<AlignmentGeometry> alignment,
  required Widget child,
  double? widthFactor,
  double? heightFactor,
})
```

Creates an animated [Align] whose [AlignmentGeometry] animation updates the widget.

See also:

- [Align.new].

## 实例属性

### alignment
no setter
The animation that controls the child's alignment.

### child
The widget below this widget in the tree.

{@macro flutter.widgets.ProxyWidget.child}

### heightFactor
If non-null, the child's height factor, see [Align.heightFactor].

### widthFactor
If non-null, the child's width factor, see [Align.widthFactor].

