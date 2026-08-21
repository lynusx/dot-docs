---
title: AppBarThemeData
slug: AppBarThemeData-class
---

为后代 [AppBar] 组件定义默认属性值。

后代组件通过 [AppBarTheme.of] 获取当前的 [AppBarThemeData] 对象。可以使用 [AppBarThemeData.copyWith] 自定义 [AppBarThemeData] 实例。

通常，[AppBarThemeData] 会作为整体 [Theme] 的一部分，通过 [ThemeData.appBarTheme] 指定。

[AppBarThemeData] 的所有属性默认均为 `null`。当属性为 null 时，如果 [ThemeData] 中存在相应的值，[AppBar] 会使用该值，否则会提供自己的默认值。详情请参阅各个 [AppBar] 属性。

另请参阅：

- [AppBar]，即此主题所配置的组件。
- [ThemeData]，用于描述应用程序的整体主题信息。

## 构造函数

### new

```dart
const AppBarThemeData({
  Color? backgroundColor,
  Color? foregroundColor,
  @Deprecated(
    'Use backgroundColor instead. '
    'This feature was deprecated after v3.33.0-0.2.pre.',
  )
  Color? color,
  double? elevation,
  double? scrolledUnderElevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  ShapeBorder? shape,
  IconThemeData? iconTheme,
  IconThemeData? actionsIconTheme,
  bool? centerTitle,
  double? titleSpacing,
  double? leadingWidth,
  double? toolbarHeight,
  TextStyle? toolbarTextStyle,
  TextStyle? titleTextStyle,
  SystemUiOverlayStyle? systemOverlayStyle,
  EdgeInsetsGeometry? actionsPadding,
})
```

创建一个可用于 [ThemeData.appBarTheme] 的 app bar 主题。

## 静态方法

### lerp

```dart
AppBarThemeData lerp(AppBarThemeData a, AppBarThemeData b, double t)
```

在两个 app bar 主题之间进行线性插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### actionsIconTheme

覆盖 [AppBar.actionsIconTheme] 的默认值。

### actionsPadding

覆盖 [AppBar.actionsPadding] 的默认值。

### backgroundColor

覆盖 [AppBar.backgroundColor] 的默认值。

### centerTitle

覆盖 [AppBar.centerTitle] 的默认值。

### elevation

覆盖 [AppBar.elevation] 的默认值。

### foregroundColor

覆盖 [AppBar.foregroundColor] 的默认值。

### iconTheme

覆盖 [AppBar.iconTheme] 的默认值。

### leadingWidth

覆盖 [AppBar.leadingWidth] 的默认值。

### scrolledUnderElevation

覆盖 [AppBar.scrolledUnderElevation] 的默认值。

### shadowColor

覆盖 [AppBar.shadowColor] 的默认值。

### shape

覆盖 [AppBar.shape] 的默认值。

### surfaceTintColor

覆盖 [AppBar.surfaceTintColor] 的默认值。

### systemOverlayStyle

覆盖 [AppBar.systemOverlayStyle] 的默认值。

### titleSpacing

覆盖 [AppBar.titleSpacing] 的默认值。

### titleTextStyle

覆盖 [AppBar.titleTextStyle] 的默认值。

### toolbarHeight

覆盖 [AppBar.toolbarHeight] 的默认值。

### toolbarTextStyle

覆盖 [AppBar.toolbarTextStyle] 的默认值。

## 实例方法

### copyWith

```dart
AppBarThemeData copyWith({
  Color? backgroundColor,
  Color? foregroundColor,
  @Deprecated(
    'Use backgroundColor instead. '
    'This feature was deprecated after v3.33.0-0.2.pre.',
  )
  Color? color,
  double? elevation,
  double? scrolledUnderElevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  ShapeBorder? shape,
  IconThemeData? iconTheme,
  IconThemeData? actionsIconTheme,
  bool? centerTitle,
  double? titleSpacing,
  double? leadingWidth,
  double? toolbarHeight,
  TextStyle? toolbarTextStyle,
  TextStyle? titleTextStyle,
  SystemUiOverlayStyle? systemOverlayStyle,
  EdgeInsetsGeometry? actionsPadding,
})
```

创建此对象的副本，并将给定字段替换为新值。
