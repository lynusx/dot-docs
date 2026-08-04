---
title: Rectangle
slug: Rectangle-class
---

A class for representing two-dimensional rectangles whose properties are immutable.

**Legacy:** New usages of [Rectangle] are discouraged.

- If you are using the `Rectangle` class with `dart:html`, we recommend migrating to `package:web`. To learn how and why to migrate, check out the [migration guide](https://dart.dev/go/package-web).
- If you want to store the boundaries of a rectangle in some coordinate system, consider using a [record](https://dart.dev/language/records). Depending on how you will use it, this could look like `var boundaries = (mixX: x1, maxX: x2, minY: y1, maxY: y2)`.
- If you need to perform intersection calculations or containment checks, consider using a dedicated library, such as [`package:vector_math`](https://pub.dev/packages/vector_math).
- If you are developing a Flutter application or package, consider using the [`Rect`](https://api.flutter.dev/flutter/dart-ui/Rect-class.html) type from `dart:ui`.

## 构造函数

### new

```dart
const Rectangle(T left, T top, T width, T height)
```

Create a rectangle spanned by `(left, top)` and `(left+width, top+height)`.

The rectangle contains the points with x-coordinate between `left` and `left + width`, and with y-coordinate between `top` and `top + height`, both inclusive.

The `width` and `height` should be non-negative. If `width` or `height` are negative, they are clamped to zero.

If `width` and `height` are zero, the "rectangle" comprises only the single point `(left, top)`.

Example:
```dart
var rectangle = const Rectangle(20, 50, 300, 600);
print(rectangle.left); // 20
print(rectangle.top); // 50
print(rectangle.right); // 320
print(rectangle.bottom); // 650
```

**Legacy:** New usages of [Rectangle] are discouraged. To learn more, check out the [Rectangle] class API docs.

### fromPoints

```dart
Rectangle.fromPoints(Point<T> a, Point<T> b)
```

Create a rectangle spanned by the points [a] and [b];

The rectangle contains the points with x-coordinate between `a.x` and `b.x`, and with y-coordinate between `a.y` and `b.y`, both inclusive.

If the distance between `a.x` and `b.x` is not representable (which can happen if one or both is a double), the actual right edge might be slightly off from `max(a.x, b.x)`. Similar for the y-coordinates and the bottom edge.

Example:
```dart
var leftTop = const Point(20, 50);
var rightBottom = const Point(300, 600);

var rectangle = Rectangle.fromPoints(leftTop, rightBottom);
print(rectangle); // Rectangle (20, 50) 280 x 550
print(rectangle.left); // 20
print(rectangle.top); // 50
print(rectangle.right); // 300
print(rectangle.bottom); // 600
```

