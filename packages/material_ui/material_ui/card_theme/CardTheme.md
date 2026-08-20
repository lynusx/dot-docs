---
title: CardTheme
slug: CardTheme-class
---

Defines default property values for descendant [Card] widgets.

Descendant widgets obtain the current [CardThemeData] object using [CardTheme.of]. Instances of [CardThemeData] can be customized with [CardThemeData.copyWith].

Typically a [CardThemeData] is specified as part of the overall [Theme] with [ThemeData.cardTheme].

All [CardThemeData] properties are `null` by default. When null, the [Card] will use the values from [ThemeData] if they exist, otherwise it will provide its own defaults.

See also:

- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const CardTheme({
  super.key,
  Clip? clipBehavior,
  Color? color,
  Color? surfaceTintColor,
  Color? shadowColor,
  double? elevation,
  EdgeInsetsGeometry? margin,
  ShapeBorder? shape,
  CardThemeData? data,
  Widget? child,
})
```

Creates a theme that can be used for [ThemeData.cardTheme].

The [elevation] must be null or non-negative.

## 静态方法

### lerp

```dart
CardTheme lerp(CardTheme? a, CardTheme? b, double t)
```

Linearly interpolate between two Card themes.

{@macro dart.ui.shadow.lerp}

This method is obsolete and will be deprecated in a future release: please use the [CardThemeData.lerp] instead.

### of

```dart
CardThemeData of(BuildContext context)
```

Returns the configuration [data] from the closest [CardTheme] ancestor.

If there is no ancestor, it returns [ThemeData.cardTheme].

Typical usage is as follows:

```dart
CardThemeData theme = CardTheme.of(context);
```

## 实例属性

### clipBehavior

no setter
Overrides the default value for [Card.clipBehavior].

This property is obsolete and will be deprecated in a future release: please use the [CardThemeData.clipBehavior] property in [data] instead.

### color

no setter
Overrides the default value for [Card.color].

This property is obsolete and will be deprecated in a future release: please use the [CardThemeData.color] property in [data] instead.

### data

no setter
The properties used for all descendant [Card] widgets.

### elevation

no setter
Overrides the default value for [Card.elevation].

This property is obsolete and will be deprecated in a future release: please use the [CardThemeData.elevation] property in [data] instead.

### margin

no setter
Overrides the default value for [Card.margin].

This property is obsolete and will be deprecated in a future release: please use the [CardThemeData.margin] property in [data] instead.

### shadowColor

no setter
Overrides the default value for [Card.shadowColor].

This property is obsolete and will be deprecated in a future release: please use the [CardThemeData.shadowColor] property in [data] instead.

### shape

no setter
Overrides the default value for [Card.shape].

This property is obsolete and will be deprecated in a future release: please use the [CardThemeData.shape] property in [data] instead.

### surfaceTintColor

no setter
Overrides the default value for [Card.surfaceTintColor].

This property is obsolete and will be deprecated in a future release: please use the [CardThemeData.surfaceTintColor] property in [data] instead.

## 实例方法

### copyWith

```dart
CardTheme copyWith({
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

This method is obsolete and will be deprecated in a future release: please use the [CardThemeData.copyWith] instead.
