---
title: FilledButtonTheme
slug: FilledButtonTheme-class
---

Overrides the default [ButtonStyle] of its [FilledButton] descendants.

See also:

- [FilledButtonThemeData], which is used to configure this theme.
- [FilledButton.defaultStyleOf], which returns the default [ButtonStyle] for filled buttons.
- [FilledButton.styleFrom], which converts simple values into a [ButtonStyle] that's consistent with [FilledButton]'s defaults.
- [ThemeData.filledButtonTheme], which can be used to override the default [ButtonStyle] for [FilledButton]s below the overall [Theme].

## 构造函数

### new

```dart
const FilledButtonTheme({
  super.key,
  required FilledButtonThemeData data,
  required super.child,
})
```

Create a [FilledButtonTheme].

## 静态方法

### of

```dart
FilledButtonThemeData of(BuildContext context)
```

Retrieves the [FilledButtonThemeData] from the closest ancestor [FilledButtonTheme].

If there is no enclosing [FilledButtonTheme] widget, then [ThemeData.filledButtonTheme] is used.

Typical usage is as follows:

```dart
FilledButtonThemeData theme = FilledButtonTheme.of(context);
```

## 实例属性

### data

The configuration of this theme.
