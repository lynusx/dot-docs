---
title: BadgeThemeData
slug: BadgeThemeData-class
---

覆盖后代 [Badge] 组件的默认属性值。

后代组件通过 [BadgeTheme.of] 获取当前的 [BadgeThemeData] 对象。可以使用 [BadgeThemeData.copyWith] 自定义 [BadgeThemeData] 实例。

通常，[BadgeThemeData] 会作为整体 [Theme] 的一部分，通过 [ThemeData.badgeTheme] 指定。

[BadgeThemeData] 的所有属性默认均为 `null`。当属性为 null 时，如果 [ThemeData] 中存在相应的值，[Badge] 会使用该值，否则会提供自己的默认值。

另请参阅：

- [ThemeData]，用于描述应用程序的整体主题信息。

## 构造函数

### new

```dart
const BadgeThemeData({
  Color? backgroundColor,
  Color? textColor,
  double? smallSize,
  double? largeSize,
  TextStyle? textStyle,
  EdgeInsetsGeometry? padding,
  AlignmentGeometry? alignment,
  Offset? offset,
})
```

创建一组用于配置 [Badge] 的颜色、样式和尺寸属性。

## 静态方法

### lerp

```dart
BadgeThemeData lerp(BadgeThemeData? a, BadgeThemeData? b, double t)
```

在两个 [Badge] 主题之间进行线性插值。

## 实例属性

### alignment

覆盖 [Badge.alignment] 的默认值。

### backgroundColor

覆盖 [Badge.backgroundColor] 的默认值。

### largeSize

覆盖 [Badge.largeSize] 的默认值。

### offset

覆盖 [Badge.offset] 的默认值。

### padding

覆盖 [Badge.padding] 的默认值。

### smallSize

覆盖 [Badge.smallSize] 的默认值。

### textColor

覆盖 [Badge.textColor] 的默认值。

### textStyle

覆盖 [Badge.textStyle] 的默认值。

## 实例方法

### copyWith

```dart
BadgeThemeData copyWith({
  Color? backgroundColor,
  Color? textColor,
  double? smallSize,
  double? largeSize,
  TextStyle? textStyle,
  EdgeInsetsGeometry? padding,
  AlignmentGeometry? alignment,
  Offset? offset,
})
```

创建此对象的副本，并将给定字段替换为新值。
