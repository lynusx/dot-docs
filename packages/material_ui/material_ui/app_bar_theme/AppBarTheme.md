---
title: AppBarTheme
slug: AppBarTheme-class
---

为后代 [AppBar] 组件定义默认属性值。

后代组件通过 [AppBarTheme.of] 获取当前的 [AppBarThemeData] 对象。可以使用 [AppBarThemeData.copyWith] 自定义 [AppBarThemeData] 实例。

通常，[AppBarThemeData] 会作为整体 [Theme] 的一部分，通过 [ThemeData.appBarTheme] 指定。

[AppBarTheme] 的所有属性默认均为 `null`。当属性为 null 时，the

另请参阅：

- [ThemeData]，用于描述应用程序的整体主题信息。

## 构造函数

### new

```dart
const AppBarTheme({
  super.key,
  @Deprecated(
    'Use backgroundColor instead. '
    'This feature was deprecated after v3.33.0-0.2.pre.',
  )
  Color? color,
  Color? backgroundColor,
  Color? foregroundColor,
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
  AppBarThemeData? data,
  Widget? child,
})
```

创建一个可用于 [ThemeData.appBarTheme] 的主题。

## 静态方法

### lerp

```dart
AppBarTheme lerp(AppBarTheme? a, AppBarTheme? b, double t)
```

在两个 AppBar 主题之间进行线性插值。

{@macro dart.ui.shadow.lerp}

### of

```dart
AppBarThemeData of(BuildContext context)
```

从最近的祖先 [AppBarTheme] 中获取 [AppBarThemeData]。

如果没有外层的 [AppBarTheme] 组件，则使用 [ThemeData.appBarTheme]。

典型用法如下：

```dart
AppBarThemeData theme = AppBarTheme.of(context);
```

## 实例属性

### actionsIconTheme

no setter
覆盖所有后代 [AppBar] 组件中 [AppBar.actionsIconTheme] 的默认值。

另请参阅：

- [iconTheme]，用于覆盖所有后代 [AppBar] 组件中 [AppBar.iconTheme] 的默认值。
- [foregroundColor]，用于覆盖所有后代 [AppBar] 组件中 [AppBar.foregroundColor] 的默认值。

### actionsPadding

no setter
覆盖所有后代 [AppBar] 组件中 [AppBar.actionsPadding] 属性的默认值。

### backgroundColor

no setter
覆盖所有后代 [AppBar] 组件中 [AppBar.backgroundColor] 的默认值。

另请参阅：

- [foregroundColor]，用于覆盖所有后代 [AppBar] 组件中 [AppBar.foregroundColor] 的默认值。

### centerTitle

no setter
覆盖所有后代 [AppBar] 组件中 [AppBar.centerTitle] 属性的默认值。

### data

no setter
用于所有后代 [AppBar] 组件的属性。

### elevation

no setter
覆盖所有后代 [AppBar] 组件中 [AppBar.elevation] 的默认值。

### foregroundColor

no setter
覆盖所有后代 [AppBar] 组件中 [AppBar.foregroundColor] 的默认值。

另请参阅：

- [backgroundColor]，用于覆盖所有后代 [AppBar] 组件中 [AppBar.backgroundColor] 的默认值。

### iconTheme

no setter
覆盖所有后代 [AppBar] 组件中 [AppBar.iconTheme] 的默认值。

另请参阅：

- [actionsIconTheme]，用于覆盖所有后代 [AppBar] 组件中 [AppBar.actionsIconTheme] 的默认值。
- [foregroundColor]，用于覆盖所有后代 [AppBar] 组件中 [AppBar.foregroundColor] 的默认值。

### leadingWidth

no setter
覆盖所有后代 [AppBar] 组件中 [AppBar.leadingWidth] 属性的默认值。

### scrolledUnderElevation

no setter
覆盖所有后代 [AppBar] 组件中 [AppBar.scrolledUnderElevation] 的默认值。

### shadowColor

no setter
覆盖所有后代 [AppBar] 组件中 [AppBar.shadowColor] 的默认值。

### shape

no setter
覆盖所有后代 [AppBar] 组件中 [AppBar.shape] 的默认值。

### surfaceTintColor

no setter
覆盖所有后代 [AppBar] 组件中 [AppBar.surfaceTintColor] 的默认值。

### systemOverlayStyle

no setter
覆盖所有后代 [AppBar] 组件中 [AppBar.systemOverlayStyle] 属性的默认值。

### titleSpacing

no setter
覆盖所有后代 [AppBar] 组件中已废弃的 [AppBar.titleSpacing] 属性的默认值。

如果为 null，[AppBar] 会使用 [NavigationToolbar.kMiddleSpacing] 的默认值。

### titleTextStyle

no setter
覆盖所有后代 [AppBar] 组件中 [AppBar.titleTextStyle] 属性的默认值。

另请参阅：

- [toolbarTextStyle]，用于覆盖所有后代 [AppBar] 组件中 [AppBar.toolbarTextStyle] 的默认值。

### toolbarHeight

no setter
覆盖所有后代 [AppBar] 组件中 [AppBar.toolbarHeight] 属性的默认值。

另请参阅：

- [AppBar.preferredHeightFor]，用于计算 AppBar 组件的整体高度，会将该值纳入考量。

### toolbarTextStyle

no setter
覆盖所有后代 [AppBar] 组件中已废弃的 [AppBar.toolbarTextStyle] 属性的默认值。

另请参阅：

- [titleTextStyle]，用于覆盖所有后代 [AppBar] 组件中 [AppBar.titleTextStyle] 的默认值。

## 实例方法

### copyWith

```dart
AppBarTheme copyWith({
  IconThemeData? actionsIconTheme,
  @Deprecated(
    'Use backgroundColor instead. '
    'This feature was deprecated after v3.33.0-0.2.pre.',
  )
  Color? color,
  Color? backgroundColor,
  Color? foregroundColor,
  double? elevation,
  double? scrolledUnderElevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  ShapeBorder? shape,
  IconThemeData? iconTheme,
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

此方法已过时，将在未来版本中被废弃：请改用 [AppBarThemeData.copyWith] 方法。
