---
title: DrawerTheme
slug: DrawerTheme-class
---

An inherited widget that defines visual properties for [Drawer]s in this widget's subtree.

Values specified here are used for [Drawer] properties that are not given an explicit non-null value.

Using this would allow you to override the [ThemeData.drawerTheme].

## 构造函数

### new

```dart
const DrawerTheme({
  Key? key,
  required DrawerThemeData data,
  required Widget child,
})
```

Creates a theme that defines the [DrawerThemeData] properties for a [Drawer].

## 静态方法

### of

```dart
DrawerThemeData of(BuildContext context)
```

Retrieves the [DrawerThemeData] from the closest ancestor [DrawerTheme].

If there is no enclosing [DrawerTheme] widget, then [ThemeData.drawerTheme] is used.

Typical usage is as follows:

```dart
DrawerThemeData theme = DrawerTheme.of(context);
```

## 实例属性

### data

Specifies the background color, scrim color, elevation, and shape for descendant [Drawer] widgets.
