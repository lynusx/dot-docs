---
title: CheckboxThemeData
slug: CheckboxThemeData-class
---

Defines default property values for descendant [Checkbox] widgets.

Descendant widgets obtain the current [CheckboxThemeData] object using [CheckboxTheme.of]. Instances of [CheckboxThemeData] can be customized with [CheckboxThemeData.copyWith].

Typically a [CheckboxThemeData] is specified as part of the overall [Theme] with [ThemeData.checkboxTheme].

All [CheckboxThemeData] properties are `null` by default. When null, the [Checkbox] will use the values from [ThemeData] if they exist, otherwise it will provide its own defaults based on the overall [Theme]'s colorScheme. See the individual [Checkbox] properties for details.

See also:

- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const CheckboxThemeData({
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  WidgetStateProperty<Color?>? fillColor,
  WidgetStateProperty<Color?>? checkColor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  MaterialTapTargetSize? materialTapTargetSize,
  VisualDensity? visualDensity,
  OutlinedBorder? shape,
  BorderSide? side,
})
```

Creates a theme that can be used for [ThemeData.checkboxTheme].

## 静态方法

### lerp

```dart
CheckboxThemeData lerp(
  CheckboxThemeData? a,
  CheckboxThemeData? b,
  double t,
)
```

Linearly interpolate between two [CheckboxThemeData]s.

{@macro dart.ui.shadow.lerp}

## 实例属性

### checkColor

{@macro flutter.material.checkbox.checkColor}

Resolves in the following states:

- [WidgetState.selected].
- [WidgetState.hovered].
- [WidgetState.focused].
- [WidgetState.disabled].

If specified, overrides the default value of [Checkbox.checkColor].

### fillColor

{@macro flutter.material.checkbox.fillColor}

If specified, overrides the default value of [Checkbox.fillColor].

### materialTapTargetSize

{@macro flutter.material.checkbox.materialTapTargetSize}

If specified, overrides the default value of [Checkbox.materialTapTargetSize].

### mouseCursor

{@macro flutter.material.checkbox.mouseCursor}

If specified, overrides the default value of [Checkbox.mouseCursor].

### overlayColor

{@macro flutter.material.checkbox.overlayColor}

If specified, overrides the default value of [Checkbox.overlayColor].

### shape

{@macro flutter.material.checkbox.shape}

If specified, overrides the default value of [Checkbox.shape].

### side

{@macro flutter.material.checkbox.side}

If specified, overrides the default value of [Checkbox.side].

### splashRadius

{@macro flutter.material.checkbox.splashRadius}

If specified, overrides the default value of [Checkbox.splashRadius].

### visualDensity

{@macro flutter.material.checkbox.visualDensity}

If specified, overrides the default value of [Checkbox.visualDensity].

## 实例方法

### copyWith

```dart
CheckboxThemeData copyWith({
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  WidgetStateProperty<Color?>? fillColor,
  WidgetStateProperty<Color?>? checkColor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  MaterialTapTargetSize? materialTapTargetSize,
  VisualDensity? visualDensity,
  OutlinedBorder? shape,
  BorderSide? side,
})
```

Creates a copy of this object but with the given fields replaced with the new values.
