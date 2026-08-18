---
title: RadioThemeData
slug: RadioThemeData-class
---

Defines default property values for descendant [Radio] widgets.

Descendant widgets obtain the current [RadioThemeData] object using [RadioTheme.of]. Instances of [RadioThemeData] can be customized with [RadioThemeData.copyWith].

Typically a [RadioThemeData] is specified as part of the overall [Theme] with [ThemeData.radioTheme].

All [RadioThemeData] properties are `null` by default. When null, the [Radio] will use the values from [ThemeData] if they exist, otherwise it will provide its own defaults based on the overall [Theme]'s colorScheme. See the individual [Radio] properties for details.

See also:

- [ThemeData], which describes the overall theme information for the application.
- [RadioTheme], which is used by descendants to obtain the [RadioThemeData].

## 构造函数

### new

```dart
const RadioThemeData({
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  WidgetStateProperty<Color?>? fillColor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  MaterialTapTargetSize? materialTapTargetSize,
  VisualDensity? visualDensity,
  WidgetStateProperty<Color?>? backgroundColor,
  BorderSide? side,
  WidgetStateProperty<double?>? innerRadius,
})
```

Creates a theme that can be used for [ThemeData.radioTheme].

## 静态方法

### lerp

```dart
RadioThemeData lerp(RadioThemeData? a, RadioThemeData? b, double t)
```

Linearly interpolate between two [RadioThemeData]s.

{@macro dart.ui.shadow.lerp}

## 实例属性

### backgroundColor

{@macro flutter.material.Radio.backgroundColor}

If specified, overrides the default value of [Radio.backgroundColor]. The default value is transparent in all states.

### fillColor

{@macro flutter.material.radio.fillColor}

If specified, overrides the default value of [Radio.fillColor].

### innerRadius

{@macro flutter.material.Radio.innerRadius}

If specified, overrides the default value of [Radio.innerRadius]. The default value is `4.5` in all states.

### materialTapTargetSize

{@macro flutter.material.radio.materialTapTargetSize}

If specified, overrides the default value of [Radio.materialTapTargetSize]. The default value is the value of [ThemeData.materialTapTargetSize].

### mouseCursor

{@macro flutter.widget.RawRadio.mouseCursor}

If specified, overrides the default value of [Radio.mouseCursor]. The default value is [WidgetStateMouseCursor.clickable].

### overlayColor

{@macro flutter.material.radio.overlayColor}

If specified, overrides the default value of [Radio.overlayColor].

### side

{@macro flutter.material.Radio.side}

If specified, overrides the default value of [Radio.side]. The default value is a border using the fill color.

### splashRadius

{@macro flutter.material.radio.splashRadius}

If specified, overrides the default value of [Radio.splashRadius]. The default value is [kRadialReactionRadius].

### visualDensity

{@macro flutter.material.radio.visualDensity}

If specified, overrides the default value of [Radio.visualDensity]. The default value is the value of [ThemeData.visualDensity].

## 实例方法

### copyWith

```dart
RadioThemeData copyWith({
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  WidgetStateProperty<Color?>? fillColor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  MaterialTapTargetSize? materialTapTargetSize,
  VisualDensity? visualDensity,
  WidgetStateProperty<Color?>? backgroundColor,
  BorderSide? side,
  WidgetStateProperty<double?>? innerRadius,
})
```

Creates a copy of this object but with the given fields replaced with the new values.
