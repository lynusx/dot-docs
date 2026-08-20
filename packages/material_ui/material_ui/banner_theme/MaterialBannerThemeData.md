---
title: MaterialBannerThemeData
slug: MaterialBannerThemeData-class
---

Defines the visual properties of [MaterialBanner] widgets.

Descendant widgets obtain the current [MaterialBannerThemeData] object using [MaterialBannerTheme.of]. Instances of [MaterialBannerThemeData] can be customized with [MaterialBannerThemeData.copyWith].

Typically a [MaterialBannerThemeData] is specified as part of the overall [Theme] with [ThemeData.bannerTheme].

All [MaterialBannerThemeData] properties are `null` by default. When null, the [MaterialBanner] will provide its own defaults.

See also:

- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const MaterialBannerThemeData({
  Color? backgroundColor,
  Color? surfaceTintColor,
  Color? shadowColor,
  Color? dividerColor,
  TextStyle? contentTextStyle,
  double? elevation,
  EdgeInsetsGeometry? padding,
  EdgeInsetsGeometry? leadingPadding,
})
```

Creates a theme that can be used for [MaterialBannerTheme] or [ThemeData.bannerTheme].

## 静态方法

### lerp

```dart
MaterialBannerThemeData lerp(
  MaterialBannerThemeData? a,
  MaterialBannerThemeData? b,
  double t,
)
```

Linearly interpolate between two Banner themes.

{@macro dart.ui.shadow.lerp}

## 实例属性

### backgroundColor

The background color of a [MaterialBanner].

### contentTextStyle

Used to configure the [DefaultTextStyle] for the [MaterialBanner.content] widget.

### dividerColor

Overrides the default value of [MaterialBanner.dividerColor].

### elevation

Default value for [MaterialBanner.elevation].

### leadingPadding

The amount of space by which to inset [MaterialBanner.leading].

### padding

The amount of space by which to inset [MaterialBanner.content].

### shadowColor

Overrides the default value of [MaterialBanner.shadowColor].

### surfaceTintColor

Overrides the default value of [MaterialBanner.surfaceTintColor].

## 实例方法

### copyWith

```dart
MaterialBannerThemeData copyWith({
  Color? backgroundColor,
  Color? surfaceTintColor,
  Color? shadowColor,
  Color? dividerColor,
  TextStyle? contentTextStyle,
  double? elevation,
  EdgeInsetsGeometry? padding,
  EdgeInsetsGeometry? leadingPadding,
})
```

Creates a copy of this object with the given fields replaced with the new values.
