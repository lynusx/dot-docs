---
title: MaterialBasedCupertinoThemeData
slug: MaterialBasedCupertinoThemeData-class
---

A [CupertinoThemeData] that defers unspecified theme attributes to an upstream Material [ThemeData].

This type of [CupertinoThemeData] is used by the Material [Theme] to harmonize the [CupertinoTheme] with the material theme's colors and text styles.

In the most basic case, [ThemeData]'s `cupertinoOverrideTheme` is null and descendant Cupertino widgets' styling is derived from the Material theme.

To override individual parts of the Material-derived Cupertino styling, `cupertinoOverrideTheme`'s construction parameters can be used.

To completely decouple the Cupertino styling from Material theme derivation, another [CupertinoTheme] widget can be inserted as a descendant of the Material [Theme]. On a [MaterialApp], this can be done using the `builder` parameter on the constructor.

See also:

- [CupertinoThemeData], whose null constructor parameters default to reasonable iOS styling defaults rather than harmonizing with a Material theme.
- [Theme], widget which inserts a [CupertinoTheme] with this [MaterialBasedCupertinoThemeData].

## 构造函数

### new

```dart
MaterialBasedCupertinoThemeData({required ThemeData materialTheme})
```

Create a [MaterialBasedCupertinoThemeData] based on a Material [ThemeData] and its `cupertinoOverrideTheme`.

## 实例方法

### copyWith

```dart
MaterialBasedCupertinoThemeData copyWith({
  Brightness? brightness,
  Color? primaryColor,
  Color? primaryContrastingColor,
  CupertinoTextThemeData? textTheme,
  Color? barBackgroundColor,
  Color? scaffoldBackgroundColor,
  Color? selectionHandleColor,
  bool? applyThemeToAll,
})
```

override
Copies the [ThemeData]'s `cupertinoOverrideTheme`.

Only the specified override attributes of the [ThemeData]'s `cupertinoOverrideTheme` and the newly specified parameters are in the returned [CupertinoThemeData]. No derived attributes from iOS defaults or from cascaded Material theme attributes are copied.

This [copyWith] cannot change the base Material [ThemeData]. To change the base Material [ThemeData], create a new Material [Theme] and use [ThemeData.copyWith] on the Material [ThemeData] instead.

