---
title: VisualDensity
slug: VisualDensity-class
---

Defines the visual density of user interface components.

Density, in the context of a UI, is the vertical and horizontal "compactness" of the components in the UI. It is unitless, since it means different things to different UI components.

The default for visual densities is zero for both vertical and horizontal densities, which corresponds to the default visual density of components in the Material Design specification. It does not affect text sizes, icon sizes, or padding values.

The default visual density varies by platform: mobile platforms (Android, iOS, Fuchsia) use [VisualDensity.standard], while desktop platforms (macOS, Windows, Linux) use [VisualDensity.compact]. See [defaultDensityForPlatform] for more details.

For example, for buttons, it affects the spacing around the child of the button. For lists, it affects the distance between baselines of entries in the list. For chips, it only affects the vertical size, not the horizontal size.

Here are some examples of widgets that respond to density changes:

- [Checkbox]
- [Chip]
- [ElevatedButton]
- [FilledButton]
- [IconButton]
- [InputDecorator] (which gives density support to [TextField], etc.)
- [ListTile]
- [MaterialButton]
- [OutlinedButton]
- [Radio]
- [RawMaterialButton]
- [TextButton]

See also:

- [ThemeData.visualDensity], where this property is used to specify the base horizontal density of Material components.
- [Material design guidance on density](https://material.io/design/layout/applying-density.html).

## 构造函数

### new

```dart
const VisualDensity({double horizontal = 0.0, double vertical = 0.0})
```

A const constructor for [VisualDensity].

The [horizontal] and [vertical] arguments must be in the interval between [minimumDensity] and [maximumDensity], inclusive.

## 静态属性

### adaptivePlatformDensity

no setter
Returns a [VisualDensity] that is adaptive based on the current platform on which the framework is executing, from [defaultTargetPlatform].

When [defaultTargetPlatform] is a desktop platform, this returns [compact], and for other platforms, it returns a default-constructed [VisualDensity].

See also:

- [defaultDensityForPlatform] which returns a [VisualDensity] that is adaptive based on the platform given to it.
- [defaultTargetPlatform] which returns the platform on which the framework is currently executing.

### comfortable

The profile for a "comfortable" interpretation of [VisualDensity].

Individual components will interpret the density value independently, making themselves more visually dense than [standard] and less dense than [compact] to different degrees based on the Material Design specification of the "comfortable" setting for their particular use case.

It corresponds to a density value of -1 in both axes.

### compact

The profile for a "compact" interpretation of [VisualDensity].

Individual components will interpret the density value independently, making themselves more visually dense than [standard] and [comfortable] to different degrees based on the Material Design specification of the "comfortable" setting for their particular use case.

It corresponds to a density value of -2 in both axes.

### maximumDensity

The maximum allowed density.

### minimumDensity

The minimum allowed density.

### standard

The default profile for [VisualDensity] in [ThemeData].

This default value represents a visual density that is less dense than either [comfortable] or [compact], and corresponds to density values of zero in both axes.

## 静态方法

### defaultDensityForPlatform

```dart
VisualDensity defaultDensityForPlatform(TargetPlatform platform)
```

Returns a [VisualDensity] that is adaptive based on the given [platform].

For mobile platforms (Android, iOS, Fuchsia), this returns [VisualDensity.standard], and for desktop platforms (macOS, Windows, Linux), it returns [VisualDensity.compact].

See also:

- [adaptivePlatformDensity] which returns a [VisualDensity] that is adaptive based on [defaultTargetPlatform].

### lerp

```dart
VisualDensity lerp(VisualDensity a, VisualDensity b, double t)
```

Linearly interpolate between two densities.

## 实例属性

### baseSizeAdjustment

no setter
The base adjustment in logical pixels of the visual density of UI components.

The input density values are multiplied by a constant to arrive at a base size adjustment that fits Material Design guidelines.

Individual components may adjust this value based upon their own individual interpretation of density.

### horizontal

The horizontal visual density of UI components.

This property affects only the horizontal spacing between and within components, to allow for different UI visual densities. It does not affect text sizes, icon sizes, or padding values. The default value is 0.0, corresponding to the metrics specified in the Material Design specification. The value can range from [minimumDensity] to [maximumDensity], inclusive.

See also:

- [ThemeData.visualDensity], where this property is used to specify the base horizontal density of Material components.
- [Material design guidance on density](https://material.io/design/layout/applying-density.html).

### vertical

The vertical visual density of UI components.

This property affects only the vertical spacing between and within components, to allow for different UI visual densities. It does not affect text sizes, icon sizes, or padding values. The default value is 0.0, corresponding to the metrics specified in the Material Design specification. The value can range from [minimumDensity] to [maximumDensity], inclusive.

See also:

- [ThemeData.visualDensity], where this property is used to specify the base vertical density of Material components.
- [Material design guidance on density](https://material.io/design/layout/applying-density.html).

## 实例方法

### copyWith

```dart
VisualDensity copyWith({double? horizontal, double? vertical})
```

Copy the current [VisualDensity] with the given values replacing the current values.

### effectiveConstraints

```dart
BoxConstraints effectiveConstraints(BoxConstraints constraints)
```

Return a copy of [constraints] whose minimum width and height have been updated with the [baseSizeAdjustment].

The resulting minWidth and minHeight values are clamped to not exceed the maxWidth and maxHeight values, respectively.
