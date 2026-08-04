---
title: BottomNavigationBarTheme
slug: BottomNavigationBarTheme-class
---

Applies a bottom navigation bar theme to descendant [BottomNavigationBar] widgets.

Descendant widgets obtain the current theme's [BottomNavigationBarTheme] object using [BottomNavigationBarTheme.of]. When a widget uses [BottomNavigationBarTheme.of], it is automatically rebuilt if the theme later changes.

A bottom navigation theme can be specified as part of the overall Material theme using [ThemeData.bottomNavigationBarTheme].

See also:

- [BottomNavigationBarThemeData], which describes the actual configuration of a bottom navigation bar theme.

## 构造函数

### new

```dart
const BottomNavigationBarTheme({
  Key? key,
  required BottomNavigationBarThemeData data,
  required Widget child,
})
```

Constructs a bottom navigation bar theme that configures all descendant [BottomNavigationBar] widgets.

## 静态方法

### of

```dart
BottomNavigationBarThemeData of(BuildContext context)
```

Returns the configuration [data] from the closest [BottomNavigationBarTheme] ancestor. If there is no ancestor, it returns [ThemeData.bottomNavigationBarTheme]. Applications can assume that the returned value will not be null.

Typical usage is as follows:

```dart
BottomNavigationBarThemeData theme = BottomNavigationBarTheme.of(context);
```

## 实例属性

### data
The properties used for all descendant [BottomNavigationBar] widgets.

