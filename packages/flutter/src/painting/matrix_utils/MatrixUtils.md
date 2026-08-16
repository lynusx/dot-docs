---
title: MatrixUtils
slug: MatrixUtils-class
---

用于处理矩阵的实用函数。

## 静态方法

### createCylindricalProjectionTransform

```dart
Matrix4 createCylindricalProjectionTransform({
  required double radius,
  required double angle,
  double perspective = 0.001,
  Axis orientation = Axis.vertical,
})
```

创建一个变换矩阵，用于模拟将应用此变换的平面沿切线方向卷曲成圆柱体，然后从圆柱体外部的一点观察该圆柱体所产生的效果。

`radius` 用于模拟平面被卷曲成的圆柱体的半径。如果将该变换应用于一个 0 维的点而非平面，那么当旋转角度从 0 变化到 ±90 度时，该点会沿 `orientation` 指定的 [Axis]（轴）平移 ± `radius` 像素。

正的 `radius` 表示对象在 `angle` 为 0 时距离最近，负的 `radius` 表示对象在 `angle` 为 π（即 180 度）时距离最近。

`angle` 参数是对象与观察点之间的角度差，以弧度为单位。当 `radius` 为正值时，正的 `angle` 会在 `orientation` 为垂直方向时使对象向上移动，在水平方向时使对象向右移动。

当 `radius` 为正值时，无论 `radius` 和 `perspective` 取何值，此变换始终确保 `angle` 为 0 时变换后的对象与变换前保持完全相同的大小。

`perspective` 参数是一个介于 0 和 1 之间的数值：0 表示从无限远处以无限窄的视野观察对象，1 表示从无限近处以无限宽的视野观察对象。默认值为一个合理但任意选定的 0.001。

`orientation` 表示旋转轴的方向。

由于观察位置是一个点，因此在旋转角度达到或超过 ±π/2（即 90 度）时，永远无法看到圆柱体的外侧；而当 `perspective` 大于 0 时，在旋转角度到达 π/2 之前，几乎总会看到圆柱体的内侧，或者变换后平面的背面。

### forceToPoint

```dart
Matrix4 forceToPoint(Offset offset)
```

返回一个矩阵，该矩阵将所有点都变换到 [offset]。

### getAsScale

```dart
double? getAsScale(Matrix4 transform)
```

如果给定的 [transform] 矩阵只是一个对称的 2D 缩放变换，则将其作为描述统一缩放比例的 [double] 值返回。

否则返回 null。

### getAsTranslation

```dart
Offset? getAsTranslation(Matrix4 transform)
```

如果给定的 [transform] 矩阵只是一个 2D 平移，则将其作为 [Offset] 值返回。

否则返回 null。

### inverseTransformRect

```dart
Rect inverseTransformRect(Matrix4 transform, Rect rect)
```

返回一个矩形，该矩形是对给定矩形应用给定矩阵的逆矩阵作为透视变换后所得结果的边界。

此函数假定给定的矩形位于 z 等于 0.0 的平面中。变换后的矩形会先被投影回 z 等于 0.0 的平面，然后才计算其边界矩形。

### isIdentity

```dart
bool isIdentity(Matrix4 a)
```

给定矩阵是否为单位矩阵。

### matrixEquals

```dart
bool matrixEquals(Matrix4? a, Matrix4? b)
```

如果给定的两个矩阵完全相等，则返回 true，否则返回 false。null 值会被视为单位矩阵。

### multiplyInPlace

```dart
void multiplyInPlace(Matrix4 a, Matrix4 b)
```

计算矩阵乘法 `a x b` 的结果，并将结果存储到 `b` 中。

此函数不会改变参数 `a`，因此在需要原地进行左乘运算时很有用。若需要原地进行右乘运算，请参阅 [Matrix4.multiply]。

### transformPoint

```dart
Offset transformPoint(Matrix4 transform, Offset point)
```

将给定矩阵作为透视变换应用于给定的点。

此函数假定给定的点的 z 坐标为 0.0，结果中的 z 坐标会被忽略。

虽然并不常见，但当给定的 `point` 在应用 `transform` 后，在齐次坐标系中变为"无穷远点"时，此方法可能会返回 (NaN, NaN)。例如，[RenderObject] 可能会将其 transform 设置为零矩阵，以表示其内容当前不可见。此时尝试将 `Offset` 转换到该坐标空间，结果始终为 (NaN, NaN)。

### transformRect

```dart
Rect transformRect(Matrix4 transform, Rect rect)
```

返回一个矩形，该矩形是对给定矩形应用给定矩阵作为透视变换后所得结果的边界。

此函数假定给定的矩形位于 z 等于 0.0 的平面中。变换后的矩形会先被投影回 z 等于 0.0 的平面，然后才计算其边界矩形。
