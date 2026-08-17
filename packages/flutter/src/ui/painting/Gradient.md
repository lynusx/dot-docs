---
title: Gradient
slug: Gradient-class
---

一种渲染颜色渐变的着色器（由 [Paint.shader] 使用）。

渐变有多种类型，由此类的各个构造函数分别表示。

另请参阅：

- [Gradient](https://api.flutter.dev/flutter/painting/Gradient-class.html)，[painting] 库中的类。

## 构造函数

### linear

```dart
Gradient.linear(
  Offset from,
  Offset to,
  List<Color> colors, [
  List<double>? colorStops,
  TileMode tileMode = TileMode.clamp,
  Float64List? matrix4,
])
```

创建一个从 `from` 到 `to` 的线性渐变。

如果提供了 `colorStops`，`colorStops[i]` 是一个 0.0 到 1.0 之间的数字，指定 `color[i]` 在渐变中的起始位置。如果未提供 `colorStops`，则隐式假定只有两个色标，分别位于 0.0 和 1.0（因此 `color` 必须只有两个元素）。小于 0.0 的色标值会被向上舍入为 0.0，大于 1.0 的色标值会被向下舍入为 1.0。每个色标值都必须大于或等于前一个色标值，不满足此条件的色标值会被向上舍入为前一个色标值。

`from` 之前和 `to` 之后的行为由 `tileMode` 参数描述，详情参阅 [TileMode] 枚举。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_clamp_linear.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_decal_linear.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_mirror_linear.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_repeated_linear.png)

如果 `from`、`to`、`colors` 或 `tileMode` 为空，或 `colors`、`colorStops` 中包含空值，此构造函数会抛出 [NoSuchMethodError]。

如果提供了 `matrix4`，渐变填充会相对于局部坐标系，按指定的 4x4 矩阵进行变换。`matrix4` 必须是打包为 16 个值的列主序矩阵列表。

### radial

```dart
Gradient.radial(
  Offset center,
  double radius,
  List<Color> colors, [
  List<double>? colorStops,
  TileMode tileMode = TileMode.clamp,
  Float64List? matrix4,
  Offset? focal,
  double focalRadius = 0.0,
])
```

创建一个以 `center` 为圆心、在距圆心 `radius` 处结束的径向渐变。

如果提供了 `colorStops`，`colorStops[i]` 是一个 0.0 到 1.0 之间的数字，指定 `color[i]` 在渐变中的起始位置。如果未提供 `colorStops`，则隐式假定只有两个色标，分别位于 0.0 和 1.0（因此 `color` 必须只有两个元素）。小于 0.0 的色标值会被向上舍入为 0.0，大于 1.0 的色标值会被向下舍入为 1.0。每个色标值都必须大于或等于前一个色标值，不满足此条件的色标值会被向上舍入为前一个色标值。

半径之前和之后的行为由 `tileMode` 参数描述，详情参阅 [TileMode] 枚举。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_clamp_radial.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_decal_radial.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_mirror_radial.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_repeated_radial.png)

如果 `center`、`radius`、`colors` 或 `tileMode` 为空，或 `colors`、`colorStops` 中包含空值，此构造函数会抛出 [NoSuchMethodError]。

如果提供了 `matrix4`，渐变填充会相对于局部坐标系，按指定的 4x4 矩阵进行变换。`matrix4` 必须是打包为 16 个值的列主序矩阵列表。

如果提供了 `focal` 且不等于 `center`，同时提供了 `focalRadius` 且不等于 0.0，生成的着色器将是一个双点圆锥形径向渐变，其中 `focal` 是焦点圆的圆心，`focalRadius` 是该圆的半径。如果提供了 `focal` 且不等于 `center`，则这两个偏移量中至少有一个不能等于 [Offset.zero]。

### sweep

```dart
Gradient.sweep(
  Offset center,
  List<Color> colors, [
  List<double>? colorStops,
  TileMode tileMode = TileMode.clamp,
  double startAngle = 0.0,
  double endAngle = math.pi * 2,
  Float64List? matrix4,
])
```

创建一个以 `center` 为圆心、从 `startAngle` 开始到 `endAngle` 结束的扫描渐变。

`startAngle` 和 `endAngle` 应以弧度提供，0 弧度指向 `center` 右侧的水平方向，正角度沿 `center` 顺时针方向增加。

如果提供了 `colorStops`，`colorStops[i]` 是一个 0.0 到 1.0 之间的数字，指定 `colors[i]` 在渐变中的起始位置。如果未提供 `colorStops`，则隐式假定只有两个色标，分别位于 0.0 和 1.0（因此 `colors` 必须只有两个元素）。小于 0.0 的色标值会被向上舍入为 0.0，大于 1.0 的色标值会被向下舍入为 1.0。每个色标值都必须大于或等于前一个色标值，不满足此条件的色标值会被向上舍入为前一个色标值。

`startAngle` 和 `endAngle` 参数定义了要绘制的角度扇形。角度以从 x 轴正方向顺时针度量的弧度表示，超出 `[0, 2π]` 范围的值会通过取模运算归一化到该范围内。渐变只会绘制在 `startAngle` 和 `endAngle` 之间的扇形区域，`tileMode` 决定渐变在此扇形之外的行为。

`tileMode` 参数指定渐变应如何处理 `startAngle` 和 `endAngle` 定义的角度扇形之外的区域：

`startAngle` 之前和 `endAngle` 之后的行为由 `tileMode` 参数描述，详情参阅 [TileMode] 枚举。

- [TileMode.clamp]：边缘颜色向无穷远延伸。
- [TileMode.mirror]：渐变重复出现，每次方向交替。
- [TileMode.repeated]：渐变沿相同方向重复出现。
- [TileMode.decal]：只绘制渐变角度扇形内的颜色，其余区域为透明黑色。

如果指定了 [colorStops] 参数，它的取值数量必须与 [colors] 相同，用于指定每个色标在 0.0 到 1.0 之间的位置。如果为空，则假定均匀分布。色标值必须按升序排列，色标值 0.0 对应 [startAngle]，色标值 1.0 对应 [endAngle]。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_clamp_sweep.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_decal_sweep.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_mirror_sweep.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_repeated_sweep.png)

如果 `center`、`colors`、`tileMode`、`startAngle` 或 `endAngle` 为空，或 `colors`、`colorStops` 中包含空值，此构造函数会抛出 [NoSuchMethodError]。

如果提供了 `matrix4`，渐变填充会相对于局部坐标系，按指定的 4x4 矩阵进行变换。`matrix4` 必须是打包为 16 个值的列主序矩阵列表。
