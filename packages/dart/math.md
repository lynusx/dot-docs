---
title: math
slug: math-library
---

Mathematical constants and functions, plus a random number generator.

To use this library in your code:
```dart
import 'dart:math';
```

## Random
[Random] is a generator of [bool], [int] or [double] values.
```dart
var intValue = Random().nextInt(10); // Value is >= 0 and < 10.
var doubleValue = Random().nextDouble(); // Value is >= 0.0 and < 1.0.
var boolValue = Random().nextBool(); // true or false, with equal chance.
```

## Point
[Point] is a utility class for representing two-dimensional positions.
```dart
var leftTop = const Point(0, 0);
var rightBottom = const Point(200, 400);
```

## Rectangle
[Rectangle] is a class for representing two-dimensional axis-aligned rectangles whose properties are immutable.

Create a rectangle spanned by the points.
```dart
var leftTop = const Point(20, 50);
var rightBottom = const Point(300, 600);
var rectangle = Rectangle.fromPoints(leftTop, rightBottom);
print(rectangle.left); // 20
print(rectangle.top); // 50
print(rectangle.right); // 300
print(rectangle.bottom); // 600
```

Create a rectangle spanned by `(left, top)` and `(left+width, top+height)`.
```dart
var rectangle = const Rectangle(20, 50, 300, 600);
print(rectangle.left); // 20
print(rectangle.top); // 50
print(rectangle.right); // 320
print(rectangle.bottom); // 650
```

## MutableRectangle
[MutableRectangle] is a class for representing two-dimensional axis-aligned rectangles with mutable properties.

Create a mutable rectangle spanned by `(left, top)` and `(left+width, top+height)`.
```dart
var rectangle = MutableRectangle(20, 50, 300, 600);
print(rectangle); // Rectangle (20, 50) 300 x 600
print(rectangle.left); // 20
print(rectangle.top); // 50
print(rectangle.right); // 320
print(rectangle.bottom); // 650

// Change rectangle width and height.
rectangle.width = 200;
rectangle.height = 100;
print(rectangle); // Rectangle (20, 50) 200 x 100
print(rectangle.left); // 20
print(rectangle.top); // 50
print(rectangle.right); // 220
print(rectangle.bottom); // 150
```

{@category Core}

