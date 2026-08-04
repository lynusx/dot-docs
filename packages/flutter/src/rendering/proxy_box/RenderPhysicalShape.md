---
title: RenderPhysicalShape
slug: RenderPhysicalShape-class
---

Creates a physical shape layer that clips its child to a [Path].

A physical shape layer casts a shadow based on its [elevation].

See also:

- [RenderPhysicalModel], which is optimized for rounded rectangles and circles.

## 构造函数

### new

```dart
RenderPhysicalShape({
  RenderBox? child,
  required CustomClipper<T>? clipper,
  Clip clipBehavior,
  double elevation = 0.0,
  required Color color,
  Color shadowColor = const Color(0xFF000000),
})
```

Creates an arbitrary shape clip.

The [color] and [clipper] parameters are required.

The [elevation] parameter must be non-negative.

