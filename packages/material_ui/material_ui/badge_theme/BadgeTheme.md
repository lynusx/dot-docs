---
title: BadgeTheme
slug: BadgeTheme-class
---

An inherited widget that overrides the default color style, and size parameters for [Badge]s in this widget's subtree.

Values specified here override the defaults for [Badge] properties which are not given an explicit non-null value.

## 构造函数

### new

```dart
const BadgeTheme({
  super.key,
  required BadgeThemeData data,
  required super.child,
})
```

Creates a theme that overrides the default color parameters for [Badge]s in this widget's subtree.

## 静态方法

### of

```dart
BadgeThemeData of(BuildContext context)
```

Retrieves the [BadgeThemeData] from the closest ancestor [BadgeTheme].

If there is no enclosing [BadgeTheme] widget, then [ThemeData.badgeTheme] is used.

Typical usage is as follows:

```dart
BadgeThemeData theme = BadgeTheme.of(context);
```

## 实例属性

### data

Specifies the default color and size overrides for descendant [Badge] widgets.
