---
title: OutlinedButtonTheme
slug: OutlinedButtonTheme-class
---

Overrides the default [ButtonStyle] of its [OutlinedButton] descendants.

See also:

- [OutlinedButtonThemeData], which is used to configure this theme.
- [OutlinedButton.defaultStyleOf], which returns the default [ButtonStyle] for outlined buttons.
- [OutlinedButton.styleFrom], which converts simple values into a [ButtonStyle] that's consistent with [OutlinedButton]'s defaults.
- [ThemeData.outlinedButtonTheme], which can be used to override the default [ButtonStyle] for [OutlinedButton]s below the overall [Theme].

## 构造函数

### new

```dart
const OutlinedButtonTheme({
  Key? key,
  required OutlinedButtonThemeData data,
  required Widget child,
})
```

Create a [OutlinedButtonTheme].

## 静态方法

### of

```dart
OutlinedButtonThemeData of(BuildContext context)
```

Retrieves the [OutlinedButtonThemeData] from the closest ancestor [OutlinedButtonTheme].

If there is no enclosing [OutlinedButtonTheme] widget, then [ThemeData.outlinedButtonTheme] is used.

Typical usage is as follows:

```dart
OutlinedButtonThemeData theme = OutlinedButtonTheme.of(context);
```

## 实例属性

### data
The configuration of this theme.

