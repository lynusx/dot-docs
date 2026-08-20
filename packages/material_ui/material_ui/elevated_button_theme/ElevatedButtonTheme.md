---
title: ElevatedButtonTheme
slug: ElevatedButtonTheme-class
---

Overrides the default [ButtonStyle] of its [ElevatedButton] descendants.

See also:

- [ElevatedButtonThemeData], which is used to configure this theme.
- [ElevatedButton.defaultStyleOf], which returns the default [ButtonStyle] for elevated buttons.
- [ElevatedButton.styleFrom], which converts simple values into a [ButtonStyle] that's consistent with [ElevatedButton]'s defaults.
- [ThemeData.elevatedButtonTheme], which can be used to override the default [ButtonStyle] for [ElevatedButton]s below the overall [Theme].

## 构造函数

### new

```dart
const ElevatedButtonTheme({
  super.key,
  required ElevatedButtonThemeData data,
  required super.child,
})
```

Create a [ElevatedButtonTheme].

## 静态方法

### of

```dart
ElevatedButtonThemeData of(BuildContext context)
```

Retrieves the [ElevatedButtonThemeData] from the closest ancestor [ElevatedButtonTheme].

If there is no enclosing [ElevatedButtonTheme] widget, then [ThemeData.elevatedButtonTheme] is used.

Typical usage is as follows:

```dart
ElevatedButtonThemeData theme = ElevatedButtonTheme.of(context);
```

## 实例属性

### data

The configuration of this theme.
