---
title: RotationTransition
slug: RotationTransition-class
---

Animates the rotation of a widget.

Here's an illustration of the [RotationTransition] widget, with it's [turns] animated by a [CurvedAnimation] set to [Curves.elasticOut]:
{@animation 300 378 https://flutter.github.io/assets-for-api-docs/assets/widgets/rotation_transition.mp4}

{@tool dartpad}
The following code implements the [RotationTransition] as seen in the video above:

** See code in examples/api/lib/widgets/transitions/rotation_transition.0.dart **
{@end-tool}

See also:

- [ScaleTransition], a widget that animates the scale of a transformed widget.
- [SizeTransition], a widget that animates its own size and clips and aligns its child.

## 构造函数

### new

```dart
const RotationTransition({
  Key? key,
  required Animation<double> turns,
  Alignment alignment = Alignment.center,
  FilterQuality? filterQuality,
  Widget? child,
})
```

Creates a rotation transition.

## 实例属性

### turns
no setter
The animation that controls the rotation of the child.

