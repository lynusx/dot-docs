---
title: CardThemeData
slug: CardThemeData-class
---

Defines default property values for descendant [Card] widgets.

Descendant widgets obtain the current [CardThemeData] object using `CardTheme.of(context)`. Instances of [CardThemeData] can be customized with [CardThemeData.copyWith].

Typically a [CardThemeData] is specified as part of the overall [Theme] with [ThemeData.cardTheme].

All [CardThemeData] properties are `null` by default. When null, the [Card] will use the values from [ThemeData] if they exist, otherwise it will provide its own defaults. See the individual [Card] properties for details.

See also:

- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const CardThemeData({
  Clip? clipBehavior,
  Color? color,
  Color? shadowColor,
  Color? surfaceTintColor,
  double? elevation,
  EdgeInsetsGeometry? margin,
  ShapeBorder? shape,
})
```

Creates a theme that can be used for [ThemeData.cardTheme].

The [elevation] must be null or non-negative.

## 静态方法

### lerp

```dart
CardThemeData lerp(CardThemeData? a, CardThemeData? b, double t)
```

Linearly interpolate between two Card themes.

{@macro dart.ui.shadow.lerp}

## 实例属性

### clipBehavior

Overrides the default value for [Card.clipBehavior].

### color

Overrides the default value for [Card.color].

### elevation

Overrides the default value for [Card.elevation].

### margin

Overrides the default value for [Card.margin].

### shadowColor

Overrides the default value for [Card.shadowColor].

### shape

Overrides the default value for [Card.shape].

### surfaceTintColor

Overrides the default value for [Card.surfaceTintColor].

## 实例方法

### copyWith

```dart
CardThemeData copyWith({
  Clip? clipBehavior,
  Color? color,
  Color? shadowColor,
  Color? surfaceTintColor,
  double? elevation,
  EdgeInsetsGeometry? margin,
  ShapeBorder? shape,
})
```

Creates a copy of this object with the given fields replaced with the new values.
