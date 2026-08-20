---
title: ToggleButtonsThemeData
slug: ToggleButtonsThemeData-class
---

Defines default property values for descendant [ToggleButtons] widgets.

Descendant widgets obtain the current [ToggleButtonsThemeData] object using [ToggleButtonsTheme.of]. Instances of [ToggleButtonsThemeData] can be customized with [ToggleButtonsThemeData.copyWith].

Typically a [ToggleButtonsThemeData] is specified as part of the overall [Theme] with [ThemeData.toggleButtonsTheme].

See also:

- [ToggleButtonsTheme], which describes the actual configuration of a toggle buttons theme.

## 构造函数

### new

```dart
const ToggleButtonsThemeData({
  TextStyle? textStyle,
  BoxConstraints? constraints,
  Color? color,
  Color? selectedColor,
  Color? disabledColor,
  Color? fillColor,
  Color? focusColor,
  Color? highlightColor,
  Color? hoverColor,
  Color? splashColor,
  Color? borderColor,
  Color? selectedBorderColor,
  Color? disabledBorderColor,
  BorderRadius? borderRadius,
  double? borderWidth,
})
```

Creates the set of color and border properties used to configure [ToggleButtons].

## 静态方法

### lerp

```dart
ToggleButtonsThemeData? lerp(
  ToggleButtonsThemeData? a,
  ToggleButtonsThemeData? b,
  double t,
)
```

Linearly interpolate between two toggle buttons themes.

## 实例属性

### borderColor

The border color to display when the toggle button is enabled.

### borderRadius

The radii of the border's corners.

### borderWidth

The width of the border surrounding each toggle button.

This applies to both the greater surrounding border, as well as the borders dividing each toggle button.

To render a hairline border (one physical pixel), set borderWidth to 0.0. See [BorderSide.width] for more details on hairline borders.

### color

The color for descendant [Text] and [Icon] widgets if the toggle button is enabled.

### constraints

Defines the button's size.

Typically used to constrain the button's minimum size.

### disabledBorderColor

The border color to display when the toggle button is disabled.

### disabledColor

The color for descendant [Text] and [Icon] widgets if the toggle button is disabled.

### fillColor

The fill color for selected toggle buttons.

### focusColor

The color to use for filling the button when the button has input focus.

### highlightColor

The highlight color for the toggle button's [InkWell].

### hoverColor

The color to use for filling the toggle button when the button has a pointer hovering over it.

### selectedBorderColor

The border color to display when the toggle button is selected.

### selectedColor

The color for descendant [Text] and [Icon] widgets if the toggle button is selected.

### splashColor

The splash color for the toggle button's [InkWell].

### textStyle

The default text style for [ToggleButtons.children].

[TextStyle.color] will be ignored and substituted by [color], [selectedColor] or [disabledColor] depending on whether the buttons are active, selected, or disabled.

## 实例方法

### copyWith

```dart
ToggleButtonsThemeData copyWith({
  TextStyle? textStyle,
  BoxConstraints? constraints,
  Color? color,
  Color? selectedColor,
  Color? disabledColor,
  Color? fillColor,
  Color? focusColor,
  Color? highlightColor,
  Color? hoverColor,
  Color? splashColor,
  Color? borderColor,
  Color? selectedBorderColor,
  Color? disabledBorderColor,
  BorderRadius? borderRadius,
  double? borderWidth,
})
```

Creates a copy of this object but with the given fields replaced with the new values.
