---
title: ScrollbarThemeData
slug: ScrollbarThemeData-class
---

Defines default property values for descendant [Scrollbar] widgets.

Descendant widgets obtain the current [ScrollbarThemeData] object with `ScrollbarTheme.of(context)`. Instances of [ScrollbarThemeData] can be customized with [ScrollbarThemeData.copyWith].

Typically the [ScrollbarThemeData] of a [ScrollbarTheme] is specified as part of the overall [Theme] with [ThemeData.scrollbarTheme].

All [ScrollbarThemeData] properties are `null` by default. When null, the [Scrollbar] computes its own default values, typically based on the overall theme's [ThemeData.colorScheme].

See also:

- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const ScrollbarThemeData({
  WidgetStateProperty<bool?>? thumbVisibility,
  WidgetStateProperty<double?>? thickness,
  WidgetStateProperty<bool?>? trackVisibility,
  Radius? radius,
  WidgetStateProperty<Color?>? thumbColor,
  WidgetStateProperty<Color?>? trackColor,
  WidgetStateProperty<Color?>? trackBorderColor,
  double? crossAxisMargin,
  double? mainAxisMargin,
  double? minThumbLength,
  bool? interactive,
})
```

Creates a theme that can be used for [ThemeData.scrollbarTheme].

## 静态方法

### lerp

```dart
ScrollbarThemeData lerp(
  ScrollbarThemeData? a,
  ScrollbarThemeData? b,
  double t,
)
```

Linearly interpolate between two Scrollbar themes.

{@macro dart.ui.shadow.lerp}

## 实例属性

### crossAxisMargin

Overrides the default value of the [ScrollbarPainter.crossAxisMargin] property in all descendant [Scrollbar] widgets.

See also:

- [ScrollbarPainter.crossAxisMargin], which sets the distance from the scrollbar's side to the nearest edge in logical pixels.

### interactive

Overrides the default value of [Scrollbar.interactive] in all descendant [Scrollbar] widgets.

### mainAxisMargin

Overrides the default value of the [ScrollbarPainter.mainAxisMargin] property in all descendant [Scrollbar] widgets.

See also:

- [ScrollbarPainter.mainAxisMargin], which sets the distance from the scrollbar's start and end to the edge of the viewport in logical pixels.

### minThumbLength

Overrides the default value of the [ScrollbarPainter.minLength] property in all descendant [Scrollbar] widgets.

See also:

- [ScrollbarPainter.minLength], which sets the preferred smallest size the scrollbar can shrink to when the total scrollable extent is large, the current visible viewport is small, and the viewport is not overscrolled.

### radius

Overrides the default value of [Scrollbar.radius] in all descendant widgets.

### thickness

Overrides the default value of [Scrollbar.thickness] in all descendant [Scrollbar] widgets.

Resolves in the following states:

- [WidgetState.hovered] on web and desktop platforms.

### thumbColor

Overrides the default [Color] of the [Scrollbar] thumb in all descendant [Scrollbar] widgets.

Resolves in the following states:

- [WidgetState.dragged].
- [WidgetState.hovered] on web and desktop platforms.

### thumbVisibility

Overrides the default value of [Scrollbar.thumbVisibility] in all descendant [Scrollbar] widgets.

### trackBorderColor

Overrides the default [Color] of the [Scrollbar] track border when [trackVisibility] is true in all descendant [Scrollbar] widgets.

Resolves in the following states:

- [WidgetState.hovered] on web and desktop platforms.

### trackColor

Overrides the default [Color] of the [Scrollbar] track when [trackVisibility] is true in all descendant [Scrollbar] widgets.

Resolves in the following states:

- [WidgetState.hovered] on web and desktop platforms.

### trackVisibility

Overrides the default value of [Scrollbar.trackVisibility] in all descendant [Scrollbar] widgets.

## 实例方法

### copyWith

```dart
ScrollbarThemeData copyWith({
  WidgetStateProperty<bool?>? thumbVisibility,
  WidgetStateProperty<double?>? thickness,
  WidgetStateProperty<bool?>? trackVisibility,
  bool? interactive,
  Radius? radius,
  WidgetStateProperty<Color?>? thumbColor,
  WidgetStateProperty<Color?>? trackColor,
  WidgetStateProperty<Color?>? trackBorderColor,
  double? crossAxisMargin,
  double? mainAxisMargin,
  double? minThumbLength,
})
```

Creates a copy of this object with the given fields replaced with the new values.
