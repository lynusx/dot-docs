---
title: SearchViewThemeData
slug: SearchViewThemeData-class
---

Defines the configuration of the search views created by the [SearchAnchor] widget.

Descendant widgets obtain the current [SearchViewThemeData] object using [SearchViewTheme.of].

Typically, a [SearchViewThemeData] is specified as part of the overall [Theme] with [ThemeData.searchViewTheme]. Otherwise, [SearchViewTheme] can be used to configure its own widget subtree.

All [SearchViewThemeData] properties are `null` by default. If any of these properties are null, the search view will provide its own defaults.

See also:

- [ThemeData], which describes the overall theme for the application.
- [SearchBarThemeData], which describes the theme for the search bar itself in a [SearchBar] widget.
- [SearchAnchor], which is used to open a search view route.

## 构造函数

### new

```dart
const SearchViewThemeData({
  Color? backgroundColor,
  double? elevation,
  Color? surfaceTintColor,
  BoxConstraints? constraints,
  EdgeInsetsGeometry? padding,
  EdgeInsetsGeometry? barPadding,
  bool? shrinkWrap,
  BorderSide? side,
  OutlinedBorder? shape,
  double? headerHeight,
  TextStyle? headerTextStyle,
  TextStyle? headerHintStyle,
  Color? dividerColor,
})
```

Creates a theme that can be used for [ThemeData.searchViewTheme].

## 静态方法

### lerp

```dart
SearchViewThemeData? lerp(
  SearchViewThemeData? a,
  SearchViewThemeData? b,
  double t,
)
```

Linearly interpolate between two [SearchViewThemeData]s.

## 实例属性

### backgroundColor

Overrides the default value of the [SearchAnchor.viewBackgroundColor].

### barPadding

Overrides the value of the padding for [SearchAnchor.viewBarPadding]

### constraints

Overrides the value of size constraints for [SearchAnchor.viewConstraints].

### dividerColor

Overrides the value of the divider color for [SearchAnchor.dividerColor].

### elevation

Overrides the default value of the [SearchAnchor.viewElevation].

### headerHeight

Overrides the default value of the [SearchAnchor.headerHeight].

### headerHintStyle

Overrides the default value for [SearchAnchor.headerHintStyle].

### headerTextStyle

Overrides the default value for [SearchAnchor.headerTextStyle].

### padding

Overrides the value of the padding for [SearchAnchor.viewPadding].

### shape

Overrides the default value of the [SearchAnchor.viewShape].

### shrinkWrap

Overrides the value of the shrink wrap for [SearchAnchor.shrinkWrap].

### side

Overrides the default value of the [SearchAnchor.viewSide].

### surfaceTintColor

Overrides the default value of the [SearchAnchor.viewSurfaceTintColor].

## 实例方法

### copyWith

```dart
SearchViewThemeData copyWith({
  Color? backgroundColor,
  double? elevation,
  Color? surfaceTintColor,
  BorderSide? side,
  OutlinedBorder? shape,
  double? headerHeight,
  TextStyle? headerTextStyle,
  TextStyle? headerHintStyle,
  BoxConstraints? constraints,
  EdgeInsetsGeometry? padding,
  EdgeInsetsGeometry? barPadding,
  bool? shrinkWrap,
  Color? dividerColor,
})
```

Creates a copy of this object but with the given fields replaced with the new values.
