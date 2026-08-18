---
title: SwitchThemeData
slug: SwitchThemeData-class
---

Defines default property values for descendant [Switch] widgets.

Descendant widgets obtain the current [SwitchThemeData] object using [SwitchTheme.of]. Instances of [SwitchThemeData] can be customized with [SwitchThemeData.copyWith].

Typically a [SwitchThemeData] is specified as part of the overall [Theme] with [ThemeData.switchTheme].

All [SwitchThemeData] properties are `null` by default. When null, the [Switch] will use the values from [ThemeData] if they exist, otherwise it will provide its own defaults based on the overall [Theme]'s colorScheme. See the individual [Switch] properties for details.

See also:

- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const SwitchThemeData({
  WidgetStateProperty<Color?>? thumbColor,
  WidgetStateProperty<Color?>? trackColor,
  WidgetStateProperty<Color?>? trackOutlineColor,
  WidgetStateProperty<double?>? trackOutlineWidth,
  MaterialTapTargetSize? materialTapTargetSize,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  WidgetStateProperty<Icon?>? thumbIcon,
  EdgeInsetsGeometry? padding,
})
```

Creates a theme that can be used for [ThemeData.switchTheme].

## 静态方法

### lerp

```dart
SwitchThemeData lerp(
  SwitchThemeData? a,
  SwitchThemeData? b,
  double t,
)
```

Linearly interpolate between two [SwitchThemeData]s.

{@macro dart.ui.shadow.lerp}

## 实例属性

### materialTapTargetSize

{@macro flutter.material.switch.materialTapTargetSize}

If specified, overrides the default value of [Switch.materialTapTargetSize].

### mouseCursor

{@macro flutter.material.switch.mouseCursor}

If specified, overrides the default value of [Switch.mouseCursor].

### overlayColor

{@macro flutter.material.switch.overlayColor}

If specified, overrides the default value of [Switch.overlayColor].

### padding

If specified, overrides the default value of [Switch.padding].

### splashRadius

{@macro flutter.material.switch.splashRadius}

If specified, overrides the default value of [Switch.splashRadius].

### thumbColor

{@macro flutter.material.switch.thumbColor}

If specified, overrides the default value of [Switch.thumbColor].

### thumbIcon

{@macro flutter.material.switch.thumbIcon}

It is overridden by [Switch.thumbIcon].

### trackColor

{@macro flutter.material.switch.trackColor}

If specified, overrides the default value of [Switch.trackColor].

### trackOutlineColor

{@macro flutter.material.switch.trackOutlineColor}

If specified, overrides the default value of [Switch.trackOutlineColor].

### trackOutlineWidth

{@macro flutter.material.switch.trackOutlineWidth}

If specified, overrides the default value of [Switch.trackOutlineWidth].

## 实例方法

### copyWith

```dart
SwitchThemeData copyWith({
  WidgetStateProperty<Color?>? thumbColor,
  WidgetStateProperty<Color?>? trackColor,
  WidgetStateProperty<Color?>? trackOutlineColor,
  WidgetStateProperty<double?>? trackOutlineWidth,
  MaterialTapTargetSize? materialTapTargetSize,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  WidgetStateProperty<Icon?>? thumbIcon,
  EdgeInsetsGeometry? padding,
})
```

Creates a copy of this object but with the given fields replaced with the new values.
