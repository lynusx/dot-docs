---
title: IconButtonTheme
slug: IconButtonTheme-class
---

Overrides the default [ButtonStyle] of its [IconButton] descendants.

See also:

- [IconButtonThemeData], which is used to configure this theme.
- [IconButton.styleFrom], which converts simple values into a [ButtonStyle] that's consistent with [IconButton]'s defaults.
- [ThemeData.iconButtonTheme], which can be used to override the default [ButtonStyle] for [IconButton]s below the overall [Theme].

## 构造函数

### new

```dart
const IconButtonTheme({
  super.key,
  required IconButtonThemeData data,
  required super.child,
})
```

Create a [IconButtonTheme].

## 静态方法

### of

```dart
IconButtonThemeData of(BuildContext context)
```

Retrieves the [IconButtonThemeData] from the closest ancestor [IconButtonTheme].

If there is no enclosing [IconButtonTheme] widget, then [ThemeData.iconButtonTheme] is used.

Typical usage is as follows:

```dart
IconButtonThemeData theme = IconButtonTheme.of(context);
```

## 实例属性

### data

The configuration of this theme.
