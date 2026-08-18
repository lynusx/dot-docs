---
title: ButtonBarTheme
slug: ButtonBarTheme-class
---

Applies a button bar theme to descendant [ButtonBar] widgets.

A button bar theme describes the layout and properties for the buttons contained in a [ButtonBar].

Descendant widgets obtain the current theme's [ButtonBarTheme] object using [ButtonBarTheme.of]. When a widget uses [ButtonBarTheme.of], it is automatically rebuilt if the theme later changes.

A button bar theme can be specified as part of the overall Material theme using [ThemeData.buttonBarTheme].

See also:

- [ButtonBarThemeData], which describes the actual configuration of a button bar theme.

## 构造函数

### new

```dart
const ButtonBarTheme({
  Key? key,
  required ButtonBarThemeData data,
  required Widget child,
})
```

Constructs a button bar theme that configures all descendant [ButtonBar] widgets.

## 静态方法

### of

```dart
ButtonBarThemeData of(BuildContext context)
```

Returns the configuration [data] from the closest [ButtonBarTheme] ancestor. If there is no ancestor, it returns [ThemeData.buttonBarTheme]. Applications can assume that the returned value will not be null.

Typical usage is as follows:

```dart
// ignore: deprecated_member_use
ButtonBarThemeData theme = ButtonBarTheme.of(context);
```

## 实例属性

### data

The properties used for all descendant [ButtonBar] widgets.
