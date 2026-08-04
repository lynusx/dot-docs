---
title: Transform
slug: Transform-class
---

A widget that applies a transformation before painting its child.

Unlike [RotatedBox], which applies a rotation prior to layout, this object applies its transformation just prior to painting, which means the transformation is not taken into account when calculating how much space this widget's child (and thus this widget) consumes.

{@youtube 560 315 https://www.youtube.com/watch?v=9z_YNlRlWfA}

{@tool snippet}

This example rotates and skews an orange box containing text, keeping the top right corner pinned to its original position.

```dart
ColoredBox(
  color: Colors.black,
  child: Transform(
    alignment: Alignment.topRight,
    transform: Matrix4.skewY(0.3)..rotateZ(-math.pi / 12.0),
    child: Container(
      padding: const EdgeInsets.all(8.0),
      color: const Color(0xFFE8581C),
      child: const Text('Apartment for rent!'),
    ),
  ),
)
```
{@end-tool}

See also:

- [RotatedBox], which rotates the child widget during layout, not just during painting.
- [FractionalTranslation], which applies a translation to the child that is relative to the child's size.
- [FittedBox], which sizes and positions its child widget to fit the parent according to a given [BoxFit] discipline.
- The [catalog of layout widgets](https://flutter.dev/widgets/layout/).

## 构造函数

### new

```dart
const Transform({
  Key? key,
  required Matrix4 transform,
  Offset? origin,
  AlignmentGeometry? alignment,
  bool transformHitTests = true,
  FilterQuality? filterQuality,
  Widget? child,
})
```

Creates a widget that transforms its child.

### flip

```dart
Transform.flip({
  Key? key,
  bool flipX = false,
  bool flipY = false,
  Offset? origin,
  bool transformHitTests = true,
  FilterQuality? filterQuality,
  Widget? child,
})
```

Creates a widget that mirrors its child about the widget's center point.

If `flipX` is true, the child widget will be flipped horizontally. Defaults to false.

If `flipY` is true, the child widget will be flipped vertically. Defaults to false.

If both are true, the child widget will be flipped both vertically and horizontally, equivalent to a 180 degree rotation.

{@tool snippet}

This example flips the text horizontally.

```dart
Transform.flip(
  flipX: true,
  child: const Text('Horizontal Flip'),
)
```
{@end-tool}

### rotate

```dart
Transform.rotate({
  Key? key,
  required double angle,
  Offset? origin,
  AlignmentGeometry? alignment = Alignment.center,
  bool transformHitTests = true,
  FilterQuality? filterQuality,
  Widget? child,
})
```

Creates a widget that transforms its child using a rotation around the center.

The `angle` argument gives the rotation in clockwise radians.

{@tool snippet}

This example rotates an orange box containing text around its center by fifteen degrees.

```dart
Transform.rotate(
  angle: -math.pi / 12.0,
  child: Container(
    padding: const EdgeInsets.all(8.0),
    color: const Color(0xFFE8581C),
    child: const Text('Apartment for rent!'),
  ),
)
```
{@end-tool}

See also:

- [RotationTransition], which animates changes in rotation smoothly over a given duration.

### scale

```dart
Transform.scale({
  Key? key,
  double? scale,
  double? scaleX,
  double? scaleY,
  Offset? origin,
  AlignmentGeometry? alignment = Alignment.center,
  bool transformHitTests = true,
  FilterQuality? filterQuality,
  Widget? child,
})
```

Creates a widget that scales its child along the 2D plane.

The `scaleX` argument provides the scalar by which to multiply the `x` axis, and the `scaleY` argument provides the scalar by which to multiply the `y` axis. Either may be omitted, in which case the scaling factor for that axis defaults to 1.0.

For convenience, to scale the child uniformly, instead of providing `scaleX` and `scaleY`, the `scale` parameter may be used.

At least one of `scale`, `scaleX`, and `scaleY` must be non-null. If `scale` is provided, the other two must be null; similarly, if it is not provided, one of the other two must be provided.

The [alignment] controls the origin of the scale; by default, this is the center of the box.

{@tool snippet}

This example shrinks an orange box containing text such that each dimension is half the size it would otherwise be.

```dart
Transform.scale(
  scale: 0.5,
  child: Container(
    padding: const EdgeInsets.all(8.0),
    color: const Color(0xFFE8581C),
    child: const Text('Bad Idea Bears'),
  ),
)
```
{@end-tool}

See also:

- [ScaleTransition], which animates changes in scale smoothly over a given duration.

### translate

```dart
Transform.translate({
  Key? key,
  required Offset offset,
  bool transformHitTests = true,
  FilterQuality? filterQuality,
  Widget? child,
})
```

Creates a widget that transforms its child using a translation.

The `offset` argument specifies the translation.

{@tool snippet}

This example shifts the silver-colored child down by fifteen pixels.

```dart
Transform.translate(
  offset: const Offset(0.0, 15.0),
  child: Container(
    padding: const EdgeInsets.all(8.0),
    color: const Color(0xFF7F7F7F),
    child: const Text('Quarter'),
  ),
)
```
{@end-tool}

## 实例属性

### alignment
The alignment of the origin, relative to the size of the box.

When this and [origin] are both null, the origin is the upper-left corner of this render object. The default for this field is null for some constructors, and [Alignment.center] for others.

This is equivalent to setting an origin based on the size of the box. If it is specified at the same time as the [origin], both are applied.

An [AlignmentDirectional.centerStart] value is the same as an [Alignment] whose [Alignment.x] value is `-1.0` if [Directionality.of] returns [TextDirection.ltr], and `1.0` if [Directionality.of] returns [TextDirection.rtl].	 Similarly [AlignmentDirectional.centerEnd] is the same as an [Alignment] whose [Alignment.x] value is `1.0` if [Directionality.of] returns	 [TextDirection.ltr], and `-1.0` if [Directionality.of] returns [TextDirection.rtl].

### filterQuality
The filter quality with which to apply the transform as a bitmap operation.

{@template flutter.widgets.Transform.optional.FilterQuality}
The transform will be applied by re-rendering the child if [filterQuality] is null, otherwise it controls the quality of an [ImageFilter.matrix] applied to a bitmap rendering of the child.
{@endtemplate}

### origin
The origin of the coordinate system in which to apply the matrix, described relative to the point given by [alignment].

Setting an origin is equivalent to conjugating the transform matrix by a translation. This property is provided just for convenience.

This offset is applied in addition to any [alignment] transformation, so in this example, the child is rotated about its center, since [alignment] in [Transform.rotate] defaults to [Alignment.center]:

```dart
Transform.rotate(
  angle: math.pi,
  child: Container(
   width: 150.0,
   height: 150.0,
   color: Colors.blue,
 ),
)
```

However, in this example the [origin] offset is applied after the `alignment`, so the child rotates about its bottom-right corner:

```dart
Transform.rotate(
  angle: math.pi,
  origin: const Offset(75.0, 75.0),
  child: Container(
   width: 150.0,
   height: 150.0,
   color: Colors.blue,
 ),
)
```

### transform
The matrix to transform the child by during painting.

### transformHitTests
Whether to transform registered hits into the child's resulting coordinate system.

When `true`, hit coordinates within the parent's bounds are transformed to match where the child appears visually after any transformation such as translation, rotation, scaling, or skewing.

When `false`, hit coordinates are not transformed, potentially causing taps to register in a different location relative to the child's visual position.

**Important:** Even when [transformHitTests] is true, children cannot receive events outside the parent's bounds. Hit testing always starts with the parent's own bounds check in [RenderBox.hitTest]. If the pointer is outside the parent's bounds, [RenderBox.hitTestChildren] is not invoked and the children are not considered for hit testing.

For interactive elements that need to be tappable outside their parent's original bounds, consider:
- Expanding the parent widget's bounds to encompass the transformed child.
- Using an [OverlayEntry] or [OverlayPortal] to place the widget in an [Overlay].
- Restructuring the widget hierarchy.

{@tool snippet}
This example shows a `Container` that is scaled up. Even though it appears larger, taps are only registered within the original 100x100 area of the parent `SizedBox`.

```dart
Center(
  child: SizedBox(
    width: 100.0,
    height: 100.0,
    child: Transform.scale(
      scale: 2.0,
      child: GestureDetector(
        onTap: () => debugPrint('Tapped!'),
        child: const ColoredBox(
          color: Colors.purple,
        ),
      ),
    ),
  ),
)
```
{@end-tool}

Defaults to true.

