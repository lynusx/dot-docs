---
title: SearchBarTheme
slug: SearchBarTheme-class
---

Applies a search bar theme to descendant [SearchBar] widgets.

Descendant widgets obtain the current theme's [SearchBarTheme] object using [SearchBarTheme.of]. When a widget uses [SearchBarTheme.of], it is automatically rebuilt if the theme later changes.

A search bar theme can be specified as part of the overall Material theme using [ThemeData.searchBarTheme].

See also:

- [SearchBarThemeData], which describes the actual configuration of a search bar theme.

## 构造函数

### new

```dart
const SearchBarTheme({
  Key? key,
  required SearchBarThemeData data,
  required Widget child,
})
```

Constructs a search bar theme that configures all descendant [SearchBar] widgets.

## 静态方法

### of

```dart
SearchBarThemeData of(BuildContext context)
```

Returns the configuration [data] from the closest [SearchBarTheme] ancestor. If there is no ancestor, it returns [ThemeData.searchBarTheme].

Typical usage is as follows:

```dart
SearchBarThemeData theme = SearchBarTheme.of(context);
```

## 实例属性

### data

The properties used for all descendant [SearchBar] widgets.
