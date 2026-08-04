---
title: Gradient
slug: Gradient-class
---

A shader (as used by [Paint.shader]) that renders a color gradient.

There are several types of gradients, represented by the various constructors on this class.

See also:

- [Gradient](https://api.flutter.dev/flutter/painting/Gradient-class.html), the class in the [painting] library.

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

Creates a linear gradient from `from` to `to`.

If `colorStops` is provided, `colorStops[i]` is a number from 0.0 to 1.0 that specifies where `color[i]` begins in the gradient. If `colorStops` is not provided, then only two stops, at 0.0 and 1.0, are implied (and `color` must therefore only have two entries). Stop values less than 0.0 will be rounded up to 0.0 and stop values greater than 1.0 will be rounded down to 1.0. Each stop value must be greater than or equal to the previous stop value. Stop values that do not meet this criteria will be rounded up to the previous stop value.

The behavior before `from` and after `to` is described by the `tileMode` argument. For details, see the [TileMode] enum.

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_clamp_linear.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_decal_linear.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_mirror_linear.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_repeated_linear.png)

If `from`, `to`, `colors`, or `tileMode` are null, or if `colors` or `colorStops` contain null values, this constructor will throw a [NoSuchMethodError].

If `matrix4` is provided, the gradient fill will be transformed by the specified 4x4 matrix relative to the local coordinate system. `matrix4` must be a column-major matrix packed into a list of 16 values.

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

Creates a radial gradient centered at `center` that ends at `radius` distance from the center.

If `colorStops` is provided, `colorStops[i]` is a number from 0.0 to 1.0 that specifies where `color[i]` begins in the gradient. If `colorStops` is not provided, then only two stops, at 0.0 and 1.0, are implied (and `color` must therefore only have two entries). Stop values less than 0.0 will be rounded up to 0.0 and stop values greater than 1.0 will be rounded down to 1.0. Each stop value must be greater than or equal to the previous stop value. Stop values that do not meet this criteria will be rounded up to the previous stop value.

The behavior before and after the radius is described by the `tileMode` argument. For details, see the [TileMode] enum.

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_clamp_radial.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_decal_radial.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_mirror_radial.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_repeated_radial.png)

If `center`, `radius`, `colors`, or `tileMode` are null, or if `colors` or `colorStops` contain null values, this constructor will throw a [NoSuchMethodError].

If `matrix4` is provided, the gradient fill will be transformed by the specified 4x4 matrix relative to the local coordinate system. `matrix4` must be a column-major matrix packed into a list of 16 values.

If `focal` is provided and not equal to `center` and `focalRadius` is provided and not equal to 0.0, the generated shader will be a two point conical radial gradient, with `focal` being the center of the focal circle and `focalRadius` being the radius of that circle. If `focal` is provided and not equal to `center`, at least one of the two offsets must not be equal to [Offset.zero].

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

Creates a sweep gradient centered at `center` that starts at `startAngle` and ends at `endAngle`.

`startAngle` and `endAngle` should be provided in radians, with zero radians being the horizontal line to the right of the `center` and with positive angles going clockwise around the `center`.

If `colorStops` is provided, `colorStops[i]` is a number from 0.0 to 1.0 that specifies where `colors[i]` begins in the gradient. If `colorStops` is not provided, then only two stops, at 0.0 and 1.0, are implied (and `colors` must therefore only have two entries). Stop values less than 0.0 will be rounded up to 0.0 and stop values greater than 1.0 will be rounded down to 1.0. Each stop value must be greater than or equal to the previous stop value. Stop values that do not meet this criteria will be rounded up to the previous stop value.

The `startAngle` and `endAngle` parameters define the angular sector to be painted. Angles are measured in radians clockwise from the positive x-axis. Values outside the range `[0, 2π]` are normalized to this range using modulo arithmetic. The gradient is only painted in the sector between `startAngle` and `endAngle`. The `tileMode` determines how the gradient behaves outside this sector.

The `tileMode` argument specifies how the gradient should handle areas outside the angular sector defined by `startAngle` and `endAngle`:

The behavior before `startAngle` and after `endAngle` is described by the `tileMode` argument. For details, see the [TileMode] enum.

- [TileMode.clamp]: The edge colors are extended to infinity.
- [TileMode.mirror]: The gradient is repeated, alternating direction each time.
- [TileMode.repeated]: The gradient is repeated in the same direction.
- [TileMode.decal]: Only the colors within the gradient's angular sector are drawn, with transparent black elsewhere.

The [colorStops] argument must have the same number of values as [colors], if specified. It specifies the position of each color stop between 0.0 and 1.0. If it is null, a uniform distribution is assumed. The stop values must be in ascending order. A stop value of 0.0 corresponds to [startAngle], and a stop value of 1.0 corresponds to [endAngle].

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_clamp_sweep.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_decal_sweep.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_mirror_sweep.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_repeated_sweep.png)

If `center`, `colors`, `tileMode`, `startAngle`, or `endAngle` are null, or if `colors` or `colorStops` contain null values, this constructor will throw a [NoSuchMethodError].

If `matrix4` is provided, the gradient fill will be transformed by the specified 4x4 matrix relative to the local coordinate system. `matrix4` must be a column-major matrix packed into a list of 16 values.

