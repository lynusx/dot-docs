---
title: math
slug: math-library
---

数学常量与函数，外加一个随机数生成器。

要在代码中使用此库：

```dart
import 'dart:math';
```

## Random

[Random] 是一个用于生成 [bool]、[int] 或 [double] 值的生成器。

```dart
var intValue = Random().nextInt(10); // 值 >= 0 且 < 10。
var doubleValue = Random().nextDouble(); // 值 >= 0.0 且 < 1.0。
var boolValue = Random().nextBool(); // true 或 false，概率相等。
```

## Point

[Point] 是一个用于表示二维坐标位置的工具类。

```dart
var leftTop = const Point(0, 0);
var rightBottom = const Point(200, 400);
```

## Rectangle

[Rectangle] 是一个用于表示二维轴对齐矩形的类，其属性不可变。

创建一个由两点确定范围的矩形。

```dart
var leftTop = const Point(20, 50);
var rightBottom = const Point(300, 600);
var rectangle = Rectangle.fromPoints(leftTop, rightBottom);
print(rectangle.left); // 20
print(rectangle.top); // 50
print(rectangle.right); // 300
print(rectangle.bottom); // 600
```

创建一个由 `(left, top)` 和 `(left+width, top+height)` 确定范围的矩形。

```dart
var rectangle = const Rectangle(20, 50, 300, 600);
print(rectangle.left); // 20
print(rectangle.top); // 50
print(rectangle.right); // 320
print(rectangle.bottom); // 650
```

## MutableRectangle

[MutableRectangle] 是一个用于表示二维轴对齐矩形的类，其属性可变。

创建一个由 `(left, top)` 和 `(left+width, top+height)` 确定范围的可变矩形。

```dart
var rectangle = MutableRectangle(20, 50, 300, 600);
print(rectangle); // Rectangle (20, 50) 300 x 600
print(rectangle.left); // 20
print(rectangle.top); // 50
print(rectangle.right); // 320
print(rectangle.bottom); // 650

// 修改矩形的宽度和高度。
rectangle.width = 200;
rectangle.height = 100;
print(rectangle); // Rectangle (20, 50) 200 x 100
print(rectangle.left); // 20
print(rectangle.top); // 50
print(rectangle.right); // 220
print(rectangle.bottom); // 150
```

{@category Core}
