---
title: MaterialBannerThemeData
slug: MaterialBannerThemeData-class
---

定义 [MaterialBanner] 组件的视觉属性。

后代组件通过 [MaterialBannerTheme.of] 获取当前的 [MaterialBannerThemeData] 对象。可以使用 [MaterialBannerThemeData.copyWith] 自定义 [MaterialBannerThemeData] 的实例。

通常，[MaterialBannerThemeData] 会作为整体 [Theme] 的一部分，通过 [ThemeData.bannerTheme] 指定。

所有 [MaterialBannerThemeData] 属性默认均为 `null`。当为 null 时，[MaterialBanner] 将提供自己的默认值。

另请参阅：

- [ThemeData]，描述应用程序的整体主题信息。

## 构造函数

### new

```dart
const MaterialBannerThemeData({
  Color? backgroundColor,
  Color? surfaceTintColor,
  Color? shadowColor,
  Color? dividerColor,
  TextStyle? contentTextStyle,
  double? elevation,
  EdgeInsetsGeometry? padding,
  EdgeInsetsGeometry? leadingPadding,
})
```

创建一个可用于 [MaterialBannerTheme] 或 [ThemeData.bannerTheme] 的主题。

## 静态方法

### lerp

```dart
MaterialBannerThemeData lerp(
  MaterialBannerThemeData? a,
  MaterialBannerThemeData? b,
  double t,
)
```

在两个 Banner 主题之间进行线性插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### backgroundColor

[MaterialBanner] 的背景颜色。

### contentTextStyle

用于配置 [MaterialBanner.content] 组件的 [DefaultTextStyle]。

### dividerColor

覆盖 [MaterialBanner.dividerColor] 的默认值。

### elevation

[MaterialBanner.elevation] 的默认值。

### leadingPadding

用于内缩 [MaterialBanner.leading] 的间距量。

### padding

用于内缩 [MaterialBanner.content] 的间距量。

### shadowColor

覆盖 [MaterialBanner.shadowColor] 的默认值。

### surfaceTintColor

覆盖 [MaterialBanner.surfaceTintColor] 的默认值。

## 实例方法

### copyWith

```dart
MaterialBannerThemeData copyWith({
  Color? backgroundColor,
  Color? surfaceTintColor,
  Color? shadowColor,
  Color? dividerColor,
  TextStyle? contentTextStyle,
  double? elevation,
  EdgeInsetsGeometry? padding,
  EdgeInsetsGeometry? leadingPadding,
})
```

创建此对象的一个副本，并将给定字段替换为新值。
</content>
