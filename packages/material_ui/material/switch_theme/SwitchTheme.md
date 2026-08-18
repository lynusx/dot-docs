---
title: SwitchTheme
slug: SwitchTheme-class
---

Applies a switch theme to descendant [Switch] widgets.

Descendant widgets obtain the current theme's [SwitchTheme] object using [SwitchTheme.of]. When a widget uses [SwitchTheme.of], it is automatically rebuilt if the theme later changes.

A switch theme can be specified as part of the overall Material theme using [ThemeData.switchTheme].

See also:

- [SwitchThemeData], which describes the actual configuration of a switch theme.

## 构造函数

### new

```dart
const SwitchTheme({
  Key? key,
  required SwitchThemeData data,
  required Widget child,
})
```

Constructs a switch theme that configures all descendant [Switch] widgets.

## 静态方法

### of

```dart
SwitchThemeData of(BuildContext context)
```

Returns the configuration [data] from the closest [SwitchTheme] ancestor. If there is no ancestor, it returns [ThemeData.switchTheme].

Typical usage is as follows:

```dart
SwitchThemeData theme = SwitchTheme.of(context);
```

## 实例属性

### data

The properties used for all descendant [Switch] widgets.
