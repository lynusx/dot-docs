---
title: RadioTheme
slug: RadioTheme-class
---

Applies a radio theme to descendant [Radio] widgets.

Descendant widgets obtain the current theme's [RadioTheme] object using [RadioTheme.of]. When a widget uses [RadioTheme.of], it is automatically rebuilt if the theme later changes.

A radio theme can be specified as part of the overall Material theme using [ThemeData.radioTheme].

See also:

- [RadioThemeData], which describes the actual configuration of a radio theme.

## 构造函数

### new

```dart
const RadioTheme({
  Key? key,
  required RadioThemeData data,
  required Widget child,
})
```

Constructs a radio theme that configures all descendant [Radio] widgets.

## 静态方法

### of

```dart
RadioThemeData of(BuildContext context)
```

Returns the configuration [data] from the closest [RadioTheme] ancestor. If there is no ancestor, it returns [ThemeData.radioTheme].

Typical usage is as follows:

```dart
RadioThemeData theme = RadioTheme.of(context);
```

## 实例属性

### data
The properties used for all descendant [Radio] widgets.

