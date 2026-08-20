---
title: BadgeThemeData
slug: BadgeThemeData-class
---

Overrides the default properties values for descendant [Badge] widgets.

Descendant widgets obtain the current [BadgeThemeData] object using [BadgeTheme.of]. Instances of [BadgeThemeData] can be customized with [BadgeThemeData.copyWith].

Typically a [BadgeThemeData] is specified as part of the overall [Theme] with [ThemeData.badgeTheme].

All [BadgeThemeData] properties are `null` by default. When null, the [Badge] will use the values from [ThemeData] if they exist, otherwise it will provide its own defaults.

See also:

- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const BadgeThemeData({
  Color? backgroundColor,
  Color? textColor,
  double? smallSize,
  double? largeSize,
  TextStyle? textStyle,
  EdgeInsetsGeometry? padding,
  AlignmentGeometry? alignment,
  Offset? offset,
})
```

Creates the set of color, style, and size properties used to configure [Badge].

## 静态方法

### lerp

```dart
BadgeThemeData lerp(BadgeThemeData? a, BadgeThemeData? b, double t)
```

Linearly interpolate between two [Badge] themes.

## 实例属性

### alignment

Overrides the default value for [Badge.alignment].

### backgroundColor

Overrides the default value for [Badge.backgroundColor].

### largeSize

Overrides the default value for [Badge.largeSize].

### offset

Overrides the default value for [Badge.offset].

### padding

Overrides the default value for [Badge.padding].

### smallSize

Overrides the default value for [Badge.smallSize].

### textColor

Overrides the default value for [Badge.textColor].

### textStyle

Overrides the default value for [Badge.textStyle].

## 实例方法

### copyWith

```dart
BadgeThemeData copyWith({
  Color? backgroundColor,
  Color? textColor,
  double? smallSize,
  double? largeSize,
  TextStyle? textStyle,
  EdgeInsetsGeometry? padding,
  AlignmentGeometry? alignment,
  Offset? offset,
})
```

Creates a copy of this object but with the given fields replaced with the new values.
