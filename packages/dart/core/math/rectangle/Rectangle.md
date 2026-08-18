---
title: Rectangle
slug: Rectangle-class
---

一个用于表示二维矩形的类，其属性不可变。

**旧版：** 不建议在新代码中使用 [Rectangle]。

- 如果你在 `dart:html` 中使用 `Rectangle` 类，建议迁移到 `package:web`。要了解如何以及为何迁移，请查看[迁移指南](https://dart.dev/go/package-web)。
- 如果你想在某个坐标系中存储矩形的边界，考虑使用[记录](https://dart.dev/language/records)。根据具体用法，可以写成 `var boundaries = (mixX: x1, maxX: x2, minY: y1, maxY: y2)`。
- 如果你需要执行相交计算或包含检测，考虑使用专门的库，例如 [`package:vector_math`](https://pub.dev/packages/vector_math)。
- 如果你在开发 Flutter 应用或包，考虑使用 `dart:ui` 中的 [`Rect`](https://api.flutter.dev/flutter/dart-ui/Rect-class.html) 类型。

## 构造函数

### new

```dart
const Rectangle(T left, T top, T width, T height)
```

创建一个由 `(left, top)` 和 `(left+width, top+height)` 确定范围的矩形。

此矩形包含 x 坐标介于 `left` 和 `left + width` 之间、y 坐标介于 `top` 和 `top + height` 之间的所有点（两端均含）。

`width` 和 `height` 应为非负数。如果 `width` 或 `height` 为负数，会被限制为零。

如果 `width` 和 `height` 均为零，则该“矩形”仅包含单个点 `(left, top)`。

示例：

```dart
var rectangle = const Rectangle(20, 50, 300, 600);
print(rectangle.left); // 20
print(rectangle.top); // 50
print(rectangle.right); // 320
print(rectangle.bottom); // 650
```

**旧版：** 不建议在新代码中使用 [Rectangle]。要了解更多信息，请查看 [Rectangle] 类的 API 文档。

### fromPoints

```dart
Rectangle.fromPoints(Point<T> a, Point<T> b)
```

创建一个由点 [a] 和 [b] 确定范围的矩形。

此矩形包含 x 坐标介于 `a.x` 和 `b.x` 之间、y 坐标介于 `a.y` 和 `b.y` 之间的所有点（两端均含）。

如果 `a.x` 和 `b.x` 之间的距离无法精确表示（当其中一个或两者均为 double 时可能发生），实际的右边界可能与 `max(a.x, b.x)` 略有偏差。y 坐标与下边界的情况与此类似。

示例：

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
