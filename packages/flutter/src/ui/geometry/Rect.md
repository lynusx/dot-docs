---
title: Rect
slug: Rect-class
---

一个不可变的、二维、坐标轴对齐的浮点矩形，其坐标相对于给定的原点。

可以通过 Rect 的某个构造函数创建实例，也可以使用 `&` 运算符从一个 [Offset] 和一个 [Size] 创建：

```dart
Rect myRect = const Offset(1.0, 2.0) & const Size(3.0, 4.0);
```

## 构造函数

### fromCenter

```dart
Rect.fromCenter({
  required Offset center,
  required double width,
  required double height,
})
```

通过中心点、宽度和高度构造一个矩形。

`center` 参数假定为相对于原点的偏移量。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/rect_from_center.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/rect_from_center_dark.png#gh-dark-mode-only)

### fromCircle

```dart
Rect.fromCircle({required Offset center, required double radius})
```

构造一个包围给定圆的矩形。

`center` 参数假定为相对于原点的偏移量。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/rect_from_circle.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/rect_from_circle_dark.png#gh-dark-mode-only)

### fromLTRB

```dart
const Rect.fromLTRB(double left, double top, double right, double bottom)
```

通过左、上、右、下四条边构造一个矩形。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/rect_from_ltrb.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/rect_from_ltrb_dark.png#gh-dark-mode-only)

### fromLTWH

```dart
const Rect.fromLTWH(double left, double top, double width, double height)
```

通过左边、上边、宽度和高度构造一个矩形。

要从一个 [Offset] 和一个 [Size] 构造 [Rect]，可以使用矩形构造运算符 `&`。参阅 [Offset.&]。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/rect_from_ltwh.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/rect_from_ltwh_dark.png#gh-dark-mode-only)

### fromPoints

```dart
Rect.fromPoints(Offset a, Offset b)
```

将给定的两个偏移量视为从原点出发的向量，构造能包含这两个点的最小矩形。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/rect_from_points.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/rect_from_points_dark.png#gh-dark-mode-only)

## 静态属性

### largest

覆盖整个坐标空间的矩形。

它覆盖从 -1e9,-1e9 到 1e9,1e9 的空间，这是图形操作有效的空间范围。

### zero

左、上、右、下四条边都为零的矩形。

## 静态方法

### lerp

```dart
Rect? lerp(Rect? a, Rect? b, double t)
```

在两个矩形之间进行线性插值。

如果任意一个矩形为空，会用 [Rect.zero] 代替。

`t` 参数表示时间线上的位置：0.0 表示插值尚未开始，返回 `a`（或与 `a` 等价的值）；1.0 表示插值已经完成，返回 `b`（或与 `b` 等价的值）；介于两者之间的值表示插值处于 `a` 与 `b` 之间时间线上的相应位置。插值可以外推到 0.0 到 1.0 的范围之外，因此负值和大于 1.0 的值也是合法的（例如使用 [Curves.elasticInOut] 这类曲线就很容易产生这样的值）。

`t` 的取值通常来自 [Animation\<double\>]，例如 [AnimationController]。

## 实例属性

### bottom

此矩形下边缘相对于 y 轴的偏移。

### bottomCenter

无设置器（no setter）
此矩形下边缘中点的偏移。

另请参阅 [Size.bottomCenter]。

### bottomLeft

无设置器（no setter）
此矩形下边缘与左边缘交点的偏移。

另请参阅 [Size.bottomLeft]。

### bottomRight

无设置器（no setter）
此矩形下边缘与右边缘交点的偏移。

另请参阅 [Size.bottomRight]。

### center

无设置器（no setter）
此矩形左右边缘中点与上下边缘中点之间中间位置的偏移。

另请参阅 [Size.center]。

### centerLeft

无设置器（no setter）
此矩形左边缘中点的偏移。

另请参阅 [Size.centerLeft]。

### centerRight

无设置器（no setter）
此矩形右边缘中点的偏移。

另请参阅 [Size.centerRight]。

### hasNaN

无设置器（no setter）
是否有任意维度为 `NaN`。

### height

无设置器（no setter）
此矩形上下边缘之间的距离。

### isEmpty

无设置器（no setter）
此矩形是否围出非零面积。负面积视为空。

### isFinite

无设置器（no setter）
此矩形的所有坐标是否均为有限值。

### isInfinite

无设置器（no setter）
此矩形是否存在坐标等于正无穷。

### left

此矩形左边缘相对于 x 轴的偏移。

### longestSide

无设置器（no setter）
此矩形的 [width] 与 [height] 中量级较大的那个。

### right

此矩形右边缘相对于 x 轴的偏移。

### shortestSide

无设置器（no setter）
此矩形的 [width] 与 [height] 中量级较小的那个。

### size

无设置器（no setter）
此矩形左上角与右下角之间的距离。

### top

此矩形上边缘相对于 y 轴的偏移。

### topCenter

无设置器（no setter）
此矩形上边缘中点的偏移。

另请参阅 [Size.topCenter]。

### topLeft

无设置器（no setter）
此矩形上边缘与左边缘交点的偏移。

另请参阅 [Size.topLeft]。

### topRight

无设置器（no setter）
此矩形上边缘与右边缘交点的偏移。

另请参阅 [Size.topRight]。

### width

无设置器（no setter）
此矩形左右边缘之间的距离。

## 实例方法

### contains

```dart
bool contains(Offset offset)
```

判断给定偏移量（假定相对于原点）指定的点，是否位于此矩形的左右边缘与上下边缘之间。

矩形包含其上边缘和左边缘，但不包含其下边缘和右边缘。

### deflate

```dart
Rect deflate(double delta)
```

返回一个新矩形，其各边按给定的 delta 向内移动。

### expandToInclude

```dart
Rect expandToInclude(Rect other)
```

返回一个新矩形，它是包含此矩形与给定矩形的边界框。

### inflate

```dart
Rect inflate(double delta)
```

返回一个新矩形，其各边按给定的 delta 向外移动。

### intersect

```dart
Rect intersect(Rect other)
```

返回一个新矩形，它是给定矩形与此矩形的交集。只有当两个矩形有重叠时，这一操作才有意义；如果两个矩形不重叠，得到的 Rect 的宽度或高度将为负值。

### overlaps

```dart
bool overlaps(Rect other)
```

`other` 与此矩形是否存在非零面积的重叠。

### shift

```dart
Rect shift(Offset offset)
```

返回一个按给定偏移量平移后的新矩形。

如果想按独立的 x、y 分量而非一个 [Offset] 来平移矩形，可考虑使用 [translate]。

### translate

```dart
Rect translate(double translateX, double translateY)
```

返回一个新矩形，其 x 分量加上 translateX，y 分量加上 translateY。

如果想按一个 [Offset] 而非独立的 x、y 分量来平移矩形，可考虑使用 [shift]。
