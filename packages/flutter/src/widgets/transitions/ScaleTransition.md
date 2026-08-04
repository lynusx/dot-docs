---
title: ScaleTransition
slug: ScaleTransition-class
---

Animates the scale of a transformed widget.

Here's an illustration of the [ScaleTransition] widget, with it's [scale] animated by a [CurvedAnimation] set to [Curves.fastOutSlowIn]:
{@animation 300 378 https://flutter.github.io/assets-for-api-docs/assets/widgets/scale_transition.mp4}

{@tool dartpad}
The following code implements the [ScaleTransition] as seen in the video above:

** See code in examples/api/lib/widgets/transitions/scale_transition.0.dart **
{@end-tool}

See also:

- [PositionedTransition], a widget that animates its child from a start position to an end position over the lifetime of the animation.
- [RelativePositionedTransition], a widget that transitions its child's position based on the value of a rectangle relative to a bounding box.
- [SizeTransition], a widget that animates its own size and clips and aligns its child.

## 构造函数

### new

```dart
const ScaleTransition({
  Key? key,
  required Animation<double> scale,
  Alignment alignment = Alignment.center,
  FilterQuality? filterQuality,
  Widget? child,
})
```

Creates a scale transition.

The [alignment] argument defaults to [Alignment.center].

## 实例属性

### scale
no setter
The animation that controls the scale of the child.

