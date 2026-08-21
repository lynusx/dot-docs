---
title: SnackBarThemeData
slug: SnackBarThemeData-class
---

自定义 [SnackBar] 组件的默认属性值。

后代组件通过 [SnackBarTheme.of] 获取当前的 [SnackBarThemeData] 对象。可以使用 [SnackBarThemeData.copyWith] 自定义 [SnackBarThemeData] 实例。

通常，[SnackBarThemeData] 会通过 [ThemeData.snackBarTheme] 作为整体 [Theme] 的一部分来指定。[ThemeData.snackBarTheme] 的默认值将所有属性都设为 `null`。

所有 [SnackBarThemeData] 属性默认均为 `null`。当为 null 时，[SnackBar] 会提供自己的默认值。

另请参阅：

- [ThemeData]，描述应用整体主题信息的类。

## 构造函数

### new

```dart
const SnackBarThemeData({
  Color? backgroundColor,
  Color? actionTextColor,
  Color? disabledActionTextColor,
  TextStyle? contentTextStyle,
  double? elevation,
  ShapeBorder? shape,
  SnackBarBehavior? behavior,
  double? width,
  EdgeInsets? insetPadding,
  bool? showCloseIcon,
  Color? closeIconColor,
  double? actionOverflowThreshold,
  Color? actionBackgroundColor,
  Color? disabledActionBackgroundColor,
  DismissDirection? dismissDirection,
})
```

创建一个可用于 [ThemeData.snackBarTheme] 的主题。

[elevation] 必须为 null 或非负值。

## 静态方法

### lerp

```dart
SnackBarThemeData lerp(
  SnackBarThemeData? a,
  SnackBarThemeData? b,
  double t,
)
```

在两个 SnackBar 主题之间进行线性插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### actionBackgroundColor

覆盖 [SnackBarAction.backgroundColor] 的默认值。

如果为 null，[SnackBarAction] 会回退使用 [Colors.transparent]。

### actionOverflowThreshold

覆盖 [SnackBar.actionOverflowThreshold] 的默认值。

如果提供，必须是 0 到 1 之间的值。

### actionTextColor

覆盖 [SnackBarAction.textColor] 的默认值。

如果为 null，[SnackBarAction] 默认使用 [ThemeData.colorScheme] 的 [ColorScheme.secondary]。

### backgroundColor

覆盖 [SnackBar.backgroundColor] 的默认值。

如果为 null，[SnackBar] 默认使用深灰色：`Color(0xFF323232)`。

### behavior

覆盖 [SnackBar.behavior] 的默认值。

如果为 null，[SnackBar] 默认使用 [SnackBarBehavior.fixed]。

### closeIconColor

覆盖 [SnackBar.closeIconColor] 的默认值。

此值仅在 [showCloseIcon] 为 true 时使用。

### contentTextStyle

用于配置 [SnackBar.content] 组件的 [DefaultTextStyle]。

如果为 null，[SnackBar] 会定义自己的默认值。

### disabledActionBackgroundColor

覆盖 [SnackBarAction.disabledBackgroundColor] 的默认值。

如果为 null，[SnackBarAction] 会回退使用 [Colors.transparent]。

### disabledActionTextColor

覆盖 [SnackBarAction.disabledTextColor] 的默认值。

如果为 null，[SnackBarAction] 默认使用 [ColorScheme.onSurface]，当 [Theme] 的明暗模式为 [Brightness.dark] 时不透明度设为 0.30，否则设为 0.38。

### dismissDirection

覆盖 [SnackBar.dismissDirection] 的默认值。

如果为 null，[SnackBar] 默认使用 [DismissDirection.down]。

### elevation

覆盖 [SnackBar.elevation] 的默认值。

如果为 null，[SnackBar] 使用默认值 6.0。

### insetPadding

覆盖 [SnackBar.margin] 的默认值。

此值仅在 [behavior] 为 [SnackBarBehavior.floating] 时使用。

### shape

覆盖 [SnackBar.shape] 的默认值。

如果为 null，[SnackBar] 会根据 [SnackBarBehavior] 提供不同的默认值。对于 [SnackBarBehavior.fixed]，不指定覆盖形状，因此 [SnackBar] 为矩形；对于 [SnackBarBehavior.floating]，则使用圆角半径为 4.0 的 [RoundedRectangleBorder]。

### showCloseIcon

覆盖 [SnackBar.showCloseIcon] 的默认值。

是否显示一个可选的"关闭"图标。

### width

覆盖 [SnackBar.width] 的默认值。

如果此属性为 null，则 snack bar 会占用设备的全部宽度减去外边距。此值仅在 [behavior] 为 [SnackBarBehavior.floating] 时使用。

## 实例方法

### copyWith

```dart
SnackBarThemeData copyWith({
  Color? backgroundColor,
  Color? actionTextColor,
  Color? disabledActionTextColor,
  TextStyle? contentTextStyle,
  double? elevation,
  ShapeBorder? shape,
  SnackBarBehavior? behavior,
  double? width,
  EdgeInsets? insetPadding,
  bool? showCloseIcon,
  Color? closeIconColor,
  double? actionOverflowThreshold,
  Color? actionBackgroundColor,
  Color? disabledActionBackgroundColor,
  DismissDirection? dismissDirection,
})
```

创建此对象的副本，并将给定字段替换为新值。
