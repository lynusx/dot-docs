---
title: FloatingActionButtonThemeData
slug: FloatingActionButtonThemeData-class
---

Defines default property values for descendant [FloatingActionButton] widgets.

Descendant widgets obtain the current [FloatingActionButtonThemeData] object using [FloatingActionButtonTheme.of]. Instances of [FloatingActionButtonThemeData] can be customized with [FloatingActionButtonThemeData.copyWith].

Typically a [FloatingActionButtonThemeData] is specified as part of the overall [Theme] with [ThemeData.floatingActionButtonTheme].

All [FloatingActionButtonThemeData] properties are `null` by default. When null, the [FloatingActionButton] provides its own defaults.

See also:

- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const FloatingActionButtonThemeData({
  Color? foregroundColor,
  Color? backgroundColor,
  Color? focusColor,
  Color? hoverColor,
  Color? splashColor,
  double? elevation,
  double? focusElevation,
  double? hoverElevation,
  double? disabledElevation,
  double? highlightElevation,
  ShapeBorder? shape,
  bool? enableFeedback,
  double? iconSize,
  BoxConstraints? sizeConstraints,
  BoxConstraints? smallSizeConstraints,
  BoxConstraints? largeSizeConstraints,
  BoxConstraints? extendedSizeConstraints,
  double? extendedIconLabelSpacing,
  EdgeInsetsGeometry? extendedPadding,
  TextStyle? extendedTextStyle,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
})
```

Creates a theme that can be used for [ThemeData.floatingActionButtonTheme] and [FloatingActionButtonTheme].

## 静态方法

### lerp

```dart
FloatingActionButtonThemeData? lerp(
  FloatingActionButtonThemeData? a,
  FloatingActionButtonThemeData? b,
  double t,
)
```

Linearly interpolate between two floating action button themes.

If both arguments are null then null is returned.

{@macro dart.ui.shadow.lerp}

## 实例属性

### backgroundColor

Color to be used for the unselected, enabled [FloatingActionButton]'s background.

### disabledElevation

The z-coordinate to be used for the disabled [FloatingActionButton]'s elevation foreground.

### elevation

The z-coordinate to be used for the unselected, enabled [FloatingActionButton]'s elevation foreground.

### enableFeedback

If specified, defines the feedback property for [FloatingActionButton].

If [FloatingActionButton.enableFeedback] is provided, [enableFeedback] is ignored.

### extendedIconLabelSpacing

The spacing between the icon and the label for an extended [FloatingActionButton].

### extendedPadding

The padding for an extended [FloatingActionButton]'s content.

### extendedSizeConstraints

Overrides the default size constraints for [FloatingActionButton.extended].

### extendedTextStyle

The text style for an extended [FloatingActionButton]'s label.

### focusColor

The color to use for filling the button when the button has input focus.

### focusElevation

The z-coordinate at which to place this button relative to its parent when the button has the input focus.

This controls the size of the shadow below the floating action button.

### foregroundColor

Color to be used for the unselected, enabled [FloatingActionButton]'s foreground.

### highlightElevation

The z-coordinate to be used for the selected, enabled [FloatingActionButton]'s elevation foreground.

### hoverColor

The color to use for filling the button when the button has a pointer hovering over it.

### hoverElevation

The z-coordinate at which to place this button relative to its parent when the button is enabled and has a pointer hovering over it.

This controls the size of the shadow below the floating action button.

### iconSize

Overrides the default icon size for the [FloatingActionButton];

### largeSizeConstraints

Overrides the default size constraints for [FloatingActionButton.large].

### mouseCursor

{@macro flutter.material.RawMaterialButton.mouseCursor}

If specified, overrides the default value of [FloatingActionButton.mouseCursor].

### shape

The shape to be used for the floating action button's [Material].

### sizeConstraints

Overrides the default size constraints for the [FloatingActionButton].

### smallSizeConstraints

Overrides the default size constraints for [FloatingActionButton.small].

### splashColor

The splash color for this [FloatingActionButton]'s [InkWell].

## 实例方法

### copyWith

```dart
FloatingActionButtonThemeData copyWith({
  Color? foregroundColor,
  Color? backgroundColor,
  Color? focusColor,
  Color? hoverColor,
  Color? splashColor,
  double? elevation,
  double? focusElevation,
  double? hoverElevation,
  double? disabledElevation,
  double? highlightElevation,
  ShapeBorder? shape,
  bool? enableFeedback,
  double? iconSize,
  BoxConstraints? sizeConstraints,
  BoxConstraints? smallSizeConstraints,
  BoxConstraints? largeSizeConstraints,
  BoxConstraints? extendedSizeConstraints,
  double? extendedIconLabelSpacing,
  EdgeInsetsGeometry? extendedPadding,
  TextStyle? extendedTextStyle,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
})
```

Creates a copy of this object with the given fields replaced with the new values.
