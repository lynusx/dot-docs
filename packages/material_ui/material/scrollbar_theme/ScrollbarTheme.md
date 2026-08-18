---
title: ScrollbarTheme
slug: ScrollbarTheme-class
---

Applies a scrollbar theme to descendant [Scrollbar] widgets.

Descendant widgets obtain the current theme's [ScrollbarThemeData] using [ScrollbarTheme.of]. When a widget uses [ScrollbarTheme.of], it is automatically rebuilt if the theme later changes.

A scrollbar theme can be specified as part of the overall Material theme using [ThemeData.scrollbarTheme].

See also:

- [ScrollbarThemeData], which describes the configuration of a scrollbar theme.

## 构造函数

### new

```dart
const ScrollbarTheme({
  Key? key,
  required ScrollbarThemeData data,
  required Widget child,
})
```

Constructs a scrollbar theme that configures all descendant [Scrollbar] widgets.

## 静态方法

### of

```dart
ScrollbarThemeData of(BuildContext context)
```

Returns the configuration [data] from the closest [ScrollbarTheme] ancestor. If there is no ancestor, it returns [ThemeData.scrollbarTheme].

Typical usage is as follows:

```dart
ScrollbarThemeData theme = ScrollbarTheme.of(context);
```

## 实例属性

### data

The properties used for all descendant [Scrollbar] widgets.
