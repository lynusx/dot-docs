---
title: ExpansionTileThemeData
slug: ExpansionTileThemeData-class
---

Used with [ExpansionTileTheme] to define default property values for descendant [ExpansionTile] widgets.

Descendant widgets obtain the current [ExpansionTileThemeData] object using [ExpansionTileTheme.of]. Instances of [ExpansionTileThemeData] can be customized with [ExpansionTileThemeData.copyWith].

A [ExpansionTileThemeData] is often specified as part of the overall [Theme] with [ThemeData.expansionTileTheme].

All [ExpansionTileThemeData] properties are `null` by default. When a theme property is null, the [ExpansionTile] will provide its own default based on the overall [Theme]'s textTheme and colorScheme. See the individual [ExpansionTile] properties for details.

See also:

- [ThemeData], which describes the overall theme information for the application.
- [ExpansionTileTheme] which overrides the default [ExpansionTileTheme] of its [ExpansionTile] descendants.
- [ThemeData.textTheme], text with a color that contrasts with the card and canvas colors.
- [ThemeData.colorScheme], the thirteen colors that most Material widget default colors are based on.

## 构造函数

### new

```dart
const ExpansionTileThemeData({
  Color? backgroundColor,
  Color? collapsedBackgroundColor,
  EdgeInsetsGeometry? tilePadding,
  AlignmentGeometry? expandedAlignment,
  EdgeInsetsGeometry? childrenPadding,
  Color? iconColor,
  Color? collapsedIconColor,
  Color? textColor,
  Color? collapsedTextColor,
  ShapeBorder? shape,
  ShapeBorder? collapsedShape,
  Clip? clipBehavior,
  AnimationStyle? expansionAnimationStyle,
})
```

Creates a [ExpansionTileThemeData].

## 静态方法

### lerp

```dart
ExpansionTileThemeData? lerp(
  ExpansionTileThemeData? a,
  ExpansionTileThemeData? b,
  double t,
)
```

Linearly interpolate between ExpansionTileThemeData objects.

## 实例属性

### backgroundColor

Overrides the default value of [ExpansionTile.backgroundColor].

### childrenPadding

Overrides the default value of [ExpansionTile.childrenPadding].

### clipBehavior

Overrides the default value of [ExpansionTile.clipBehavior].

### collapsedBackgroundColor

Overrides the default value of [ExpansionTile.collapsedBackgroundColor].

### collapsedIconColor

Overrides the default value of [ExpansionTile.collapsedIconColor].

### collapsedShape

Overrides the default value of [ExpansionTile.collapsedShape].

### collapsedTextColor

Overrides the default value of [ExpansionTile.collapsedTextColor].

### expandedAlignment

Overrides the default value of [ExpansionTile.expandedAlignment].

### expansionAnimationStyle

Overrides the default value of [ExpansionTile.expansionAnimationStyle].

### iconColor

Overrides the default value of [ExpansionTile.iconColor].

### shape

Overrides the default value of [ExpansionTile.shape].

### textColor

Overrides the default value of [ExpansionTile.textColor].

### tilePadding

Overrides the default value of [ExpansionTile.tilePadding].

## 实例方法

### copyWith

```dart
ExpansionTileThemeData copyWith({
  Color? backgroundColor,
  Color? collapsedBackgroundColor,
  EdgeInsetsGeometry? tilePadding,
  AlignmentGeometry? expandedAlignment,
  EdgeInsetsGeometry? childrenPadding,
  Color? iconColor,
  Color? collapsedIconColor,
  Color? textColor,
  Color? collapsedTextColor,
  ShapeBorder? shape,
  ShapeBorder? collapsedShape,
  Clip? clipBehavior,
  AnimationStyle? expansionAnimationStyle,
})
```

Creates a copy of this object with the given fields replaced with the new values.
