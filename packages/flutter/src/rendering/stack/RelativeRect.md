---
title: RelativeRect
slug: RelativeRect-class
---

An immutable 2D, axis-aligned, floating-point rectangle whose coordinates are given relative to another rectangle's edges, known as the container. Since the dimensions of the rectangle are relative to those of the container, this class has no width and height members. To determine the width or height of the rectangle, convert it to a [Rect] using [toRect()] (passing the container's own Rect), and then examine that object.

## 构造函数

### fromDirectional

```dart
RelativeRect.fromDirectional({
  required TextDirection textDirection,
  required double start,
  required double top,
  required double end,
  required double bottom,
})
```

Creates a RelativeRect from horizontal position using `start` and `end` rather than `left` and `right`.

If `textDirection` is [TextDirection.rtl], then the `start` argument is used for the [right] property and the `end` argument is used for the [left] property. Otherwise, if `textDirection` is [TextDirection.ltr], then the `start` argument is used for the [left] property and the `end` argument is used for the [right] property.

### fromLTRB

```dart
const RelativeRect.fromLTRB(
  double left,
  double top,
  double right,
  double bottom,
)
```

Creates a RelativeRect with the given values.

### fromRect

```dart
RelativeRect.fromRect(Rect rect, Rect container)
```

Creates a RelativeRect from two Rects. The second Rect provides the container, the first provides the rectangle, in the same coordinate space, that is to be converted to a RelativeRect. The output will be in the container's coordinate space.

For example, if the top left of the rect is at 0,0, and the top left of the container is at 100,100, then the top left of the output will be at -100,-100.

If the first rect is actually in the container's coordinate space, then use [RelativeRect.fromSize] and pass the container's size as the second argument instead.

### fromSize

```dart
RelativeRect.fromSize(Rect rect, Size container)
```

Creates a RelativeRect from a Rect and a Size. The Rect (first argument) and the RelativeRect (the output) are in the coordinate space of the rectangle described by the Size, with 0,0 being at the top left.

## 静态属性

### fill
A rect that covers the entire container.

## 静态方法

### lerp

```dart
RelativeRect? lerp(RelativeRect? a, RelativeRect? b, double t)
```

Linearly interpolate between two RelativeRects.

If either rect is null, this function interpolates from [RelativeRect.fill].

{@macro dart.ui.shadow.lerp}

## 实例属性

### bottom
Distance from the bottom side of the container to the bottom side of this rectangle.

May be positive if the bottom side of the rectangle is outside of the container.

### hasInsets
no setter
Returns whether any of the values are greater than zero.

This corresponds to one of the sides ([left], [top], [right], or [bottom]) having some positive inset towards the center.

### left
Distance from the left side of the container to the left side of this rectangle.

May be negative if the left side of the rectangle is outside of the container.

### right
Distance from the right side of the container to the right side of this rectangle.

May be positive if the right side of the rectangle is outside of the container.

### top
Distance from the top side of the container to the top side of this rectangle.

May be negative if the top side of the rectangle is outside of the container.

## 实例方法

### deflate

```dart
RelativeRect deflate(double delta)
```

Returns a new rectangle with edges moved inwards by the given delta.

### inflate

```dart
RelativeRect inflate(double delta)
```

Returns a new rectangle with edges moved outwards by the given delta.

### intersect

```dart
RelativeRect intersect(RelativeRect other)
```

Returns a new rectangle that is the intersection of the given rectangle and this rectangle.

### shift

```dart
RelativeRect shift(Offset offset)
```

Returns a new rectangle object translated by the given offset.

### toRect

```dart
Rect toRect(Rect container)
```

Convert this [RelativeRect] to a [Rect], in the coordinate space of the container.

See also:

- [toSize], which returns the size part of the rect, based on the size of the container.

### toSize

```dart
Size toSize(Size container)
```

Convert this [RelativeRect] to a [Size], assuming a container with the given size.

See also:

- [toRect], which also computes the position relative to the container.

