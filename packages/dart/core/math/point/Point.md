---
title: Point
slug: Point-class
---

一个用于表示二维坐标位置的工具类。

示例：

```dart
var leftTop = const Point(0, 0);
var rightBottom = const Point(200, 400);
```

**旧版：** 不建议在新代码中使用 [Point]。

- 如果你在 `dart:html` 中使用 `Point` 类，建议迁移到 `package:web`。要了解如何以及为何迁移，请查看[迁移指南](https://dart.dev/go/package-web)。
- 如果你想组合 `x` 和 `y` 坐标，考虑使用[记录](https://dart.dev/language/records)。根据具体用法，可以写成 `var point = (x, y)` 或 `var point = (x: x, y: y)`。
- 如果你想执行向量运算，如向量加法或标量乘法，考虑使用专门的向量数学库，例如 [`package:vector_math`](https://pub.dev/packages/vector_math)。
- 如果你在开发 Flutter 应用或包，考虑使用 `dart:ui` 中的 [`Offset`](https://api.flutter.dev/flutter/dart-ui/Offset-class.html) 类型。

## 构造函数

### new

```dart
const Point(T x, T y)
```

使用提供的 [x] 和 [y] 坐标创建一个点。

**旧版：** 不建议在新代码中使用 [Point]。要了解更多信息，请查看 [Point] 类的 API 文档。

## 实例属性

### magnitude

无设置器
获取原点 (0, 0) 与此点之间的直线（欧几里得）距离。

示例：

```dart
var magnitude = const Point(0, 0).magnitude; // 0.0
magnitude = const Point(10, 0).magnitude;  // 10.0
magnitude = const Point(0, -10).magnitude; // 10.0
magnitude = const Point(10, 10).magnitude;  // 14.142135623730951
```

## 实例方法

### distanceTo

```dart
double distanceTo(Point<T> other)
```

返回 `this` 与 [other] 之间的距离。

```dart
var distanceTo = const Point(0, 0).distanceTo(const Point(0, 0)); // 0.0
distanceTo = const Point(0, 0).distanceTo(const Point(10, 0)); // 10.0
distanceTo = const Point(0, 0).distanceTo(const Point(0, -10)); // 10.0
distanceTo = const Point(-10, 0).distanceTo(const Point(100, 0)); // 110.0
```

### squaredDistanceTo

```dart
T squaredDistanceTo(Point<T> other)
```

返回 `this` 与 [other] 之间的平方距离。

当不需要实际数值时，平方距离可用于比较。

示例：

```dart
var squaredDistance =
    const Point(0, 0).squaredDistanceTo(const Point(0, 0)); // 0.0
squaredDistance =
    const Point(0, 0).squaredDistanceTo(const Point(10, 0)); // 100
squaredDistance =
    const Point(0, 0).squaredDistanceTo(const Point(0, -10)); // 100
squaredDistance =
    const Point(-10, 0).squaredDistanceTo(const Point(100, 0)); // 12100
```

## 操作符

### *

```dart
Point<T> operator *(num factor)
```

将此点视为向量，按 [factor] 进行缩放。

**重要说明**：此函数接受 `num` 类型的参数，仅仅是为了让你能用 `int` 类型的因子缩放 `Point<double>` 对象。由于 `*` 操作符始终返回与调用者相同类型的 `Point`，在 `Point<int>` 上传入 double 类型的 [factor] 会_导致运行时错误_。

示例：

```dart
// 整数值。
var point = const Point(10, 100) * 10; // Point(100, 1000)
point = const Point(-10, -100) * 5; // Point(-50, -500)
// 浮点数值。
var doublePoint = Point(10.0, 100.0) * 1.5; // Point(15.0, 150.0)
// 因类型转换无效而导致运行时错误。
var newPoint = const Point(10, 100) * 1.5; // 抛出异常。
```

### +

```dart
Point<T> operator +(Point<T> other)
```

将 [other] 与 `this` 视为向量相加。

以 Point 形式返回相加得到的“向量”结果。

示例：

```dart
var point = const Point(10, 100) + const Point(10, 10); // Point(20, 110)
point = const Point(-10, -20) + const Point(10, 100); // Point(0, 80)
```

### -

```dart
Point<T> operator -(Point<T> other)
```

将 `this` 与 [other] 视为向量相减。

以 Point 形式返回相减得到的“向量”结果。

示例：

```dart
var point = const Point(10, 100) - const Point(10, 10); // Point(0, 90)
point = const Point(-10, -20) - const Point(100, 100); // Point(-110, -120)
```

### ==

```dart
bool operator ==(Object other)
```

判断 [other] 是否是与此点坐标相同的点。

如果 [other] 是一个 [Point]，且其 [x] 和 [y] 坐标与此点的对应坐标相等，则返回 `true`，否则返回 `false`。

示例：

```dart
var result = const Point(0, 0) == const Point(0, 0); // true
result = const Point(1.0, 0) == const Point(-1.0, 0); // false
```
