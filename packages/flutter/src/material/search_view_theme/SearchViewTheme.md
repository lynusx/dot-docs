---
title: SearchViewTheme
slug: SearchViewTheme-class
---

An inherited widget that defines the configuration in this widget's descendants for search view created by the [SearchAnchor] widget.

A search view theme can be specified as part of the overall Material theme using [ThemeData.searchViewTheme].

See also:

- [SearchViewThemeData], which describes the actual configuration of a search view theme.

## 构造函数

### new

```dart
const SearchViewTheme({
  Key? key,
  required SearchViewThemeData data,
  required Widget child,
})
```

Creates a const theme that controls the configurations for the search view created by the [SearchAnchor] widget.

## 静态方法

### of

```dart
SearchViewThemeData of(BuildContext context)
```

Returns the configuration [data] from the closest [SearchViewTheme] ancestor. If there is no ancestor, it returns [ThemeData.searchViewTheme].

Typical usage is as follows:

```dart
SearchViewThemeData theme = SearchViewTheme.of(context);
```

## 实例属性

### data
The properties used for all descendant [SearchAnchor] widgets.

