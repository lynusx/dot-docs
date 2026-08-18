---
title: DividerThemeData
slug: DividerThemeData-class
---

Defines the visual properties of [Divider], [VerticalDivider], dividers between [ListTile]s, and dividers between rows in [DataTable]s.

Descendant widgets obtain the current [DividerThemeData] object using [DividerTheme.of]. Instances of [DividerThemeData] can be customized with [DividerThemeData.copyWith].

Typically a [DividerThemeData] is specified as part of the overall [Theme] with [ThemeData.dividerTheme].

All [DividerThemeData] properties are `null` by default. When null, the widgets will provide their own defaults.

See also:

- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const DividerThemeData({
  Color? color,
  double? space,
  double? thickness,
  double? indent,
  double? endIndent,
  BorderRadiusGeometry? radius,
})
```

Creates a theme that can be used for [DividerTheme] or [ThemeData.dividerTheme].

## 静态方法

### lerp

```dart
DividerThemeData lerp(
  DividerThemeData? a,
  DividerThemeData? b,
  double t,
)
```

Linearly interpolate between two Divider themes.

{@macro dart.ui.shadow.lerp}

## 实例属性

### color

The color of [Divider]s and [VerticalDivider]s, also used between [ListTile]s, between rows in [DataTable]s, and so forth.

### endIndent

The amount of empty space at the trailing edge of [Divider] or bottom edge of [VerticalDivider].

### indent

The amount of empty space at the leading edge of [Divider] or top edge of [VerticalDivider].

### radius

The border radius applied to the [Divider] or [VerticalDivider].

If non-null, this radius will be used to round the corners of the divider.

### space

The [Divider]'s height or the [VerticalDivider]'s width.

This represents the amount of horizontal or vertical space the divider takes up.

### thickness

The thickness of the line drawn within the divider.

## 实例方法

### copyWith

```dart
DividerThemeData copyWith({
  Color? color,
  double? space,
  double? thickness,
  double? indent,
  double? endIndent,
  BorderRadiusGeometry? radius,
})
```

Creates a copy of this object with the given fields replaced with the new values.
