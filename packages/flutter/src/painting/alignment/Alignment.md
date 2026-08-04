---
title: Alignment
slug: Alignment-class
---

A point within a rectangle.

`Alignment(0.0, 0.0)` represents the center of the rectangle. The distance from -1.0 to +1.0 is the distance from one side of the rectangle to the other side of the rectangle. Therefore, 2.0 units horizontally (or vertically) is equivalent to the width (or height) of the rectangle.

`Alignment(-1.0, -1.0)` represents the top left of the rectangle.

`Alignment(1.0, 1.0)` represents the bottom right of the rectangle.

`Alignment(0.0, 3.0)` represents a point that is horizontally centered with respect to the rectangle and vertically below the bottom of the rectangle by the height of the rectangle.

`Alignment(0.0, -0.5)` represents a point that is horizontally centered with respect to the rectangle and vertically half way between the top edge and the center.

`Alignment(x, y)` in a rectangle with height h and width w describes the point (x * w/2 + w/2, y * h/2 + h/2) in the coordinate system of the rectangle.

[Alignment] uses visual coordinates, which means increasing [x] moves the point from left to right. To support layouts with a right-to-left [TextDirection], consider using [AlignmentDirectional], in which the direction the point moves when increasing the horizontal value depends on the [TextDirection].

A variety of widgets use [Alignment] in their configuration, most notably:

- [Align] positions a child according to an [Alignment].

See also:

- [AlignmentDirectional], which has a horizontal coordinate orientation that depends on the [TextDirection].
- [AlignmentGeometry], which is an abstract type that is agnostic as to whether the horizontal direction depends on the [TextDirection].

## 构造函数

### new

```dart
const Alignment(double x, double y)
```

Creates an alignment.

## 静态属性

### bottomCenter
The center point along the bottom edge.

### bottomLeft
The bottom left corner.

### bottomRight
The bottom right corner.

### center
The center point, both horizontally and vertically.

### centerLeft
The center point along the left edge.

### centerRight
The center point along the right edge.

### topCenter
The center point along the top edge.

### topLeft
The top left corner.

### topRight
The top right corner.

## 静态方法

### lerp

```dart
Alignment? lerp(Alignment? a, Alignment? b, double t)
```

Linearly interpolate between two [Alignment]s.

If either is null, this function interpolates from [Alignment.center].

{@macro dart.ui.shadow.lerp}

## 实例属性

### x
The distance fraction in the horizontal direction.

A value of -1.0 corresponds to the leftmost edge. A value of 1.0 corresponds to the rightmost edge. Values are not limited to that range; values less than -1.0 represent positions to the left of the left edge, and values greater than 1.0 represent positions to the right of the right edge.

### y
The distance fraction in the vertical direction.

A value of -1.0 corresponds to the topmost edge. A value of 1.0 corresponds to the bottommost edge. Values are not limited to that range; values less than -1.0 represent positions above the top, and values greater than 1.0 represent positions below the bottom.

## 实例方法

### alongOffset

```dart
Offset alongOffset(Offset other)
```

Returns the offset that is this fraction in the direction of the given offset.

### alongSize

```dart
Offset alongSize(Size other)
```

Returns the offset that is this fraction within the given size.

### inscribe

```dart
Rect inscribe(Size size, Rect rect)
```

Returns a rect of the given size, aligned within given rect as specified by this alignment.

For example, a 100×100 size inscribed on a 200×200 rect using [Alignment.topLeft] would be the 100×100 rect at the top left of the 200×200 rect.

### withinRect

```dart
Offset withinRect(Rect rect)
```

Returns the point that is this fraction within the given rect.

## 操作符

### %

```dart
Alignment operator %(double other)
```

override
Computes the remainder in each dimension by the given factor.

### *

```dart
Alignment operator *(double other)
```

override
Scales the [Alignment] in each dimension by the given factor.

### +

```dart
Alignment operator +(Alignment other)
```

Returns the sum of two [Alignment]s.

### -

```dart
Alignment operator -(Alignment other)
```

Returns the difference between two [Alignment]s.

### -

```dart
Alignment operator -()
```

override
Returns the negation of the given [Alignment].

### /

```dart
Alignment operator /(double other)
```

override
Divides the [Alignment] in each dimension by the given factor.

### ~/

```dart
Alignment operator ~/(double other)
```

override
Integer divides the [Alignment] in each dimension by the given factor.

