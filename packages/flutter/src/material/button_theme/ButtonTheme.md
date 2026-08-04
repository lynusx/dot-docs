---
title: ButtonTheme
slug: ButtonTheme-class
---

Used with [ButtonThemeData] to configure the color and geometry of buttons.

This class is planned to be deprecated in a future release. Please use one or more of these buttons and associated themes instead:

- [ElevatedButton], [ElevatedButtonTheme], [ElevatedButtonThemeData],
- [FilledButton], [FilledButtonTheme], [FilledButtonThemeData],
- [OutlinedButton], [OutlinedButtonTheme], [OutlinedButtonThemeData]
- [TextButton], [TextButtonTheme], [TextButtonThemeData],

A button theme can be specified as part of the overall Material theme using [ThemeData.buttonTheme]. The Material theme's button theme data can be overridden with [ButtonTheme].

The actual appearance of buttons depends on the button theme, the button's enabled state, its elevation (if any), and the overall [Theme].

See also:

- [RawMaterialButton], which can be used to configure a button that doesn't depend on any inherited themes.

## 构造函数

### new

```dart
ButtonTheme({
  Key? key,
  ButtonTextTheme textTheme = ButtonTextTheme.normal,
  ButtonBarLayoutBehavior layoutBehavior = ButtonBarLayoutBehavior.padded,
  double minWidth = 88.0,
  double height = 36.0,
  EdgeInsetsGeometry? padding,
  ShapeBorder? shape,
  bool alignedDropdown = false,
  Color? buttonColor,
  Color? disabledColor,
  Color? focusColor,
  Color? hoverColor,
  Color? highlightColor,
  Color? splashColor,
  ColorScheme? colorScheme,
  MaterialTapTargetSize? materialTapTargetSize,
  required Widget child,
})
```

Creates a button theme.

### fromButtonThemeData

```dart
const ButtonTheme.fromButtonThemeData({
  Key? key,
  required ButtonThemeData data,
  required Widget child,
})
```

Creates a button theme from [data].

## 静态方法

### of

```dart
ButtonThemeData of(BuildContext context)
```

Retrieves the [ButtonThemeData] from the closest ancestor [ButtonTheme] widget.

Typical usage is as follows:

```dart
ButtonThemeData theme = ButtonTheme.of(context);
```

## 实例属性

### data
Specifies the color and geometry of buttons.

