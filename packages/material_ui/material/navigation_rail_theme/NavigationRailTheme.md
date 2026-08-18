---
title: NavigationRailTheme
slug: NavigationRailTheme-class
---

An inherited widget that defines visual properties for [NavigationRail]s and [NavigationRailDestination]s in this widget's subtree.

Values specified here are used for [NavigationRail] properties that are not given an explicit non-null value.

## 构造函数

### new

```dart
const NavigationRailTheme({
  Key? key,
  required NavigationRailThemeData data,
  required Widget child,
})
```

Creates a navigation rail theme that controls the [NavigationRailThemeData] properties for a [NavigationRail].

## 静态方法

### of

```dart
NavigationRailThemeData of(BuildContext context)
```

Retrieves the [NavigationRailThemeData] from the closest ancestor [NavigationRailTheme].

If there is no enclosing [NavigationRailTheme] widget, then [ThemeData.navigationRailTheme] is used.

Typical usage is as follows:

```dart
NavigationRailThemeData theme = NavigationRailTheme.of(context);
```

## 实例属性

### data

Specifies the background color, elevation, label text style, icon theme, group alignment, and label type and border values for descendant [NavigationRail] widgets.
