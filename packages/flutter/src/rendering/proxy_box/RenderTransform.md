---
title: RenderTransform
slug: RenderTransform-class
---

Applies a transformation before painting its child.

## 构造函数

### new

```dart
RenderTransform({
  required Matrix4 transform,
  Offset? origin,
  AlignmentGeometry? alignment,
  TextDirection? textDirection,
  bool transformHitTests = true,
  FilterQuality? filterQuality,
  RenderBox? child,
})
```

Creates a render object that transforms its child.

## 实例属性

### alignment
no setter
The alignment of the origin, relative to the size of the box.

This is equivalent to setting an origin based on the size of the box. If it is specified at the same time as an offset, both are applied.

An [AlignmentDirectional.centerStart] value is the same as an [Alignment] whose [Alignment.x] value is `-1.0` if [textDirection] is [TextDirection.ltr], and `1.0` if [textDirection] is [TextDirection.rtl]. Similarly [AlignmentDirectional.centerEnd] is the same as an [Alignment] whose [Alignment.x] value is `1.0` if [textDirection] is [TextDirection.ltr], and `-1.0` if [textDirection] is [TextDirection.rtl].

### filterQuality
no setter
The filter quality with which to apply the transform as a bitmap operation.

{@macro flutter.widgets.Transform.optional.FilterQuality}

### origin
no setter
The origin of the coordinate system (relative to the upper left corner of this render object) in which to apply the matrix.

Setting an origin is equivalent to conjugating the transform matrix by a translation. This property is provided just for convenience.

### textDirection
no setter
The text direction with which to resolve [alignment].

This may be changed to null, but only after [alignment] has been changed to a value that does not depend on the direction.

### transform
The matrix to transform the child by during painting. The provided value is copied on assignment.

There is no getter for [transform], because [Matrix4] is mutable, and mutations outside of the control of the render object could not reliably be reflected in the rendering.

### transformHitTests
When set to true, hit tests are performed based on the position of the child as it is painted. When set to false, hit tests are performed ignoring the transformation.

[applyPaintTransform], and therefore [localToGlobal] and [globalToLocal], always honor the transformation, regardless of the value of this property.

## 实例方法

### rotateX

```dart
void rotateX(double radians)
```

Concatenates a rotation about the x axis into the transform.

### rotateY

```dart
void rotateY(double radians)
```

Concatenates a rotation about the y axis into the transform.

### rotateZ

```dart
void rotateZ(double radians)
```

Concatenates a rotation about the z axis into the transform.

### scale

```dart
void scale(double x, [double? y, double? z])
```

Concatenates a scale into the transform.

### setIdentity

```dart
void setIdentity()
```

Sets the transform to the identity matrix.

### translate

```dart
void translate(double x, [double y = 0.0, double z = 0.0])
```

Concatenates a translation by (x, y, z) into the transform.

