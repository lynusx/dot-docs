---
title: NavigationDrawerTheme
slug: NavigationDrawerTheme-class
---

An inherited widget that defines visual properties for [NavigationDrawer]s and [NavigationDestination]s in this widget's subtree.

Values specified here are used for [NavigationDrawer] properties that are not given an explicit non-null value.

See also:

- [ThemeData.navigationDrawerTheme], which describes the [NavigationDrawerThemeData] in the overall theme for the application.

## 构造函数

### new

```dart
const NavigationDrawerTheme({
  Key? key,
  required NavigationDrawerThemeData data,
  required Widget child,
})
```

Creates a navigation rail theme that controls the [NavigationDrawerThemeData] properties for a [NavigationDrawer].

## 静态方法

### of

```dart
NavigationDrawerThemeData of(BuildContext context)
```

Retrieves the [NavigationDrawerThemeData] from the closest ancestor [NavigationDrawerTheme].

If there is no enclosing [NavigationDrawerTheme] widget, then [ThemeData.navigationDrawerTheme] is used.

Typical usage is as follows:

```dart
NavigationDrawerThemeData theme = NavigationDrawerTheme.of(context);
```

## 实例属性

### data
Specifies the background color, label text style, icon theme, and label type values for descendant [NavigationDrawer] widgets.

