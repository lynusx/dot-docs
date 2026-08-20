---
title: TextButtonTheme
slug: TextButtonTheme-class
---

Overrides the default [ButtonStyle] of its [TextButton] descendants.

See also:

- [TextButtonThemeData], which is used to configure this theme.
- [TextButton.defaultStyleOf], which returns the default [ButtonStyle] for text buttons.
- [TextButton.styleFrom], which converts simple values into a [ButtonStyle] that's consistent with [TextButton]'s defaults.
- [ThemeData.textButtonTheme], which can be used to override the default [ButtonStyle] for [TextButton]s below the overall [Theme].

## 构造函数

### new

```dart
const TextButtonTheme({
  super.key,
  required TextButtonThemeData data,
  required super.child,
})
```

Create a [TextButtonTheme].

## 静态方法

### of

```dart
TextButtonThemeData of(BuildContext context)
```

Retrieves the [TextButtonThemeData] from the closest ancestor [TextButtonTheme].

If there is no enclosing [TextButtonTheme] widget, then [ThemeData.textButtonTheme] is used.

Typical usage is as follows:

```dart
TextButtonThemeData theme = TextButtonTheme.of(context);
```

## 实例属性

### data

The configuration of this theme.
