---
title: PhysicalShape
slug: PhysicalShape-class
---

A widget representing a physical layer that clips its children to a path.

Physical layers cast shadows based on an [elevation] which is nominally in logical pixels, coming vertically out of the rendering surface.

[PhysicalModel] does the same but only supports shapes that can be expressed as rectangles with rounded corners.

{@tool dartpad}
This example shows how to use a [PhysicalShape] on a centered [SizedBox] to clip it to a rounded rectangle using a [ShapeBorderClipper] and give it an orange color along with a shadow.

** See code in examples/api/lib/widgets/basic/physical_shape.0.dart **
{@end-tool}

See also:

- [ShapeBorderClipper], which converts a [ShapeBorder] to a [CustomClipper], as needed by this widget.

## 构造函数

### new

```dart
const PhysicalShape({
  Key? key,
  required CustomClipper<Path> clipper,
  Clip clipBehavior = Clip.none,
  double elevation = 0.0,
  required Color color,
  Color shadowColor = const Color(0xFF000000),
  Widget? child,
})
```

Creates a physical model with an arbitrary shape clip.

The [color] is required; physical things have a color.

The [elevation] must be non-negative.

## 实例属性

### clipBehavior
{@macro flutter.material.Material.clipBehavior}

Defaults to [Clip.none].

### clipper
Determines which clip to use.

If the path in question is expressed as a [ShapeBorder] subclass, consider using the [ShapeBorderClipper] delegate class to adapt the shape for use with this widget.

### color
The background color.

### elevation
The z-coordinate relative to the parent at which to place this physical object.

The value is non-negative.

### shadowColor
When elevation is non zero the color to use for the shadow color.

