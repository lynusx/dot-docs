---
title: SystemUiOverlayStyle
slug: SystemUiOverlayStyle-class
---

指定系统覆盖层样式的偏好设置。

由 [AppBar.systemOverlayStyle] 用于以声明式方式设置系统覆盖层的样式，由 [SystemChrome.setSystemUIOverlayStyle] 用于以命令式方式设置系统覆盖层的样式。

## 构造函数

### new

```dart
const SystemUiOverlayStyle({
  Color? systemNavigationBarColor,
  Color? systemNavigationBarDividerColor,
  Brightness? systemNavigationBarIconBrightness,
  bool? systemNavigationBarContrastEnforced,
  Color? statusBarColor,
  Brightness? statusBarBrightness,
  Brightness? statusBarIconBrightness,
  bool? systemStatusBarContrastEnforced,
})
```

创建一个新的 [SystemUiOverlayStyle]。

## 静态属性

### dark

系统覆盖层应以深色绘制。适用于背景为浅色的应用。

### light

系统覆盖层应以浅色绘制。适用于背景为深色的应用。

## 实例属性

### statusBarBrightness

顶部状态栏的亮度。

仅在 iOS 上生效。

### statusBarColor

顶部状态栏的颜色。

仅在 Android M 及以上版本生效。

### statusBarIconBrightness

顶部状态栏图标的亮度。

仅在 Android M 及以上版本生效。

### systemNavigationBarColor

系统底部导航栏的颜色。

仅在 Android O 及以上版本生效。

### systemNavigationBarContrastEnforced

设置透明导航栏时覆盖对比度强制策略。

在 SDK 29+（即 Android 10 及以上版本）设置透明导航栏时，可能会在按钮导航栏后方应用一层半透明的背景暗幕（body scrim），以确保按钮与应用背景之间有足够的对比度。

SDK 28 及以下版本（即 Android P 及更低版本）不会应用此背景暗幕。

将此值设为 false 会覆盖默认的背景暗幕行为。

另请参阅：

- [SystemUiOverlayStyle.systemNavigationBarColor]，设为透明时会被覆盖，以强制执行此对比度策略。

### systemNavigationBarDividerColor

系统底部导航栏与应用内容之间分隔线的颜色。

仅在 Android P 及以上版本生效。

### systemNavigationBarIconBrightness

系统导航栏图标的亮度。

仅在 Android O 及以上版本生效。设为 [Brightness.light] 时，系统导航栏图标为浅色。设为 [Brightness.dark] 时，系统导航栏图标为深色。

### systemStatusBarContrastEnforced

设置透明状态栏时覆盖对比度强制策略。

在 SDK 29+（即 Android 10 及以上版本）设置透明状态栏时，可能会应用一层半透明的背景暗幕，以确保图标与应用背景之间有足够的对比度。

SDK 28 及以下版本（即 Android P 及更低版本）不会应用此背景暗幕。

将此值设为 false 会覆盖默认的背景暗幕行为。

另请参阅：

- [SystemUiOverlayStyle.statusBarColor]，设为透明时会被覆盖，以强制执行此对比度策略。

## 实例方法

### copyWith

```dart
SystemUiOverlayStyle copyWith({
  Color? systemNavigationBarColor,
  Color? systemNavigationBarDividerColor,
  bool? systemNavigationBarContrastEnforced,
  Color? statusBarColor,
  Brightness? statusBarBrightness,
  Brightness? statusBarIconBrightness,
  bool? systemStatusBarContrastEnforced,
  Brightness? systemNavigationBarIconBrightness,
})
```

创建此主题的一份副本，其中给定字段被替换为新值。
