---
title: NavigationBarTheme
slug: NavigationBarTheme-class
---

An inherited widget that defines visual properties for [NavigationBar]s and [NavigationDestination]s in this widget's subtree.

Values specified here are used for [NavigationBar] properties that are not given an explicit non-null value.

See also:

- [ThemeData.navigationBarTheme], which describes the [NavigationBarThemeData] in the overall theme for the application.

## 构造函数

### new

```dart
const NavigationBarTheme({
  Key? key,
  required NavigationBarThemeData data,
  required Widget child,
})
```

Creates a navigation rail theme that controls the [NavigationBarThemeData] properties for a [NavigationBar].

## 静态方法

### of

```dart
NavigationBarThemeData of(BuildContext context)
```

Retrieves the [NavigationBarThemeData] from the closest ancestor [NavigationBarTheme].

If there is no enclosing [NavigationBarTheme] widget, then [ThemeData.navigationBarTheme] is used.

Typical usage is as follows:

```dart
NavigationBarThemeData theme = NavigationBarTheme.of(context);
```

## 实例属性

### data
Specifies the background color, label text style, icon theme, and label type values for descendant [NavigationBar] widgets.

