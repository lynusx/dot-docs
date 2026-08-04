---
title: MaterialBannerTheme
slug: MaterialBannerTheme-class
---

An inherited widget that defines the configuration for [MaterialBanner]s in this widget's subtree.

Values specified here are used for [MaterialBanner] properties that are not given an explicit non-null value.

## 构造函数

### new

```dart
const MaterialBannerTheme({
  Key? key,
  MaterialBannerThemeData? data,
  required Widget child,
})
```

Creates a banner theme that controls the configurations for [MaterialBanner]s in its widget subtree.

## 静态方法

### of

```dart
MaterialBannerThemeData of(BuildContext context)
```

The closest instance of this class's [data] value that encloses the given context.

If there is no ancestor, it returns [ThemeData.bannerTheme]. Applications can assume that the returned value will not be null.

Typical usage is as follows:

```dart
MaterialBannerThemeData theme = MaterialBannerTheme.of(context);
```

## 实例属性

### data
The properties for descendant [MaterialBanner] widgets.

