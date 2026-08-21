---
title: FloatingActionButtonThemeData
slug: FloatingActionButtonThemeData-class
---

为后代 [FloatingActionButton] 组件定义默认属性值。

后代组件通过 [FloatingActionButtonTheme.of] 获取当前的 [FloatingActionButtonThemeData] 对象。可以使用 [FloatingActionButtonThemeData.copyWith] 自定义 [FloatingActionButtonThemeData] 实例。

通常，[FloatingActionButtonThemeData] 会通过 [ThemeData.floatingActionButtonTheme] 作为整体 [Theme] 的一部分来指定。

[FloatingActionButtonThemeData] 的所有属性默认均为 `null`。为 null 时，[FloatingActionButton] 会提供自己的默认值。

另请参阅：

- [ThemeData]，用于描述应用程序的整体主题信息。

## 构造函数

### new

```dart
const FloatingActionButtonThemeData({
  Color? foregroundColor,
  Color? backgroundColor,
  Color? focusColor,
  Color? hoverColor,
  Color? splashColor,
  double? elevation,
  double? focusElevation,
  double? hoverElevation,
  double? disabledElevation,
  double? highlightElevation,
  ShapeBorder? shape,
  bool? enableFeedback,
  double? iconSize,
  BoxConstraints? sizeConstraints,
  BoxConstraints? smallSizeConstraints,
  BoxConstraints? largeSizeConstraints,
  BoxConstraints? extendedSizeConstraints,
  double? extendedIconLabelSpacing,
  EdgeInsetsGeometry? extendedPadding,
  TextStyle? extendedTextStyle,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
})
```

创建一个主题，可用于 [ThemeData.floatingActionButtonTheme] 和 [FloatingActionButtonTheme]。

## 静态方法

### lerp

```dart
FloatingActionButtonThemeData? lerp(
  FloatingActionButtonThemeData? a,
  FloatingActionButtonThemeData? b,
  double t,
)
```

在两个悬浮操作按钮主题之间进行线性插值。

如果两个参数都为 null，则返回 null。

{@macro dart.ui.shadow.lerp}

## 实例属性

### backgroundColor

未选中且启用状态下 [FloatingActionButton] 背景所使用的颜色。

### disabledElevation

禁用状态下 [FloatingActionButton] 高度前景所使用的 z 坐标。

### elevation

未选中且启用状态下 [FloatingActionButton] 高度前景所使用的 z 坐标。

### enableFeedback

如果指定，则定义 [FloatingActionButton] 的反馈属性。

如果提供了 [FloatingActionButton.enableFeedback]，则忽略 [enableFeedback]。

### extendedIconLabelSpacing

扩展型 [FloatingActionButton] 中图标与标签之间的间距。

### extendedPadding

扩展型 [FloatingActionButton] 内容的内边距。

### extendedSizeConstraints

覆盖 [FloatingActionButton.extended] 的默认尺寸约束。

### extendedTextStyle

扩展型 [FloatingActionButton] 标签的文本样式。

### focusColor

按钮获得输入焦点时，用于填充按钮的颜色。

### focusElevation

按钮获得输入焦点时，此按钮相对于其父组件所处的 z 坐标位置。

此属性控制悬浮操作按钮下方阴影的大小。

### foregroundColor

未选中且启用状态下 [FloatingActionButton] 前景所使用的颜色。

### highlightElevation

选中且启用状态下 [FloatingActionButton] 高度前景所使用的 z 坐标。

### hoverColor

指针悬停在按钮上方时，用于填充按钮的颜色。

### hoverElevation

按钮处于启用状态且有指针悬停在其上方时，此按钮相对于其父组件所处的 z 坐标位置。

此属性控制悬浮操作按钮下方阴影的大小。

### iconSize

覆盖 [FloatingActionButton] 的默认图标大小。

### largeSizeConstraints

覆盖 [FloatingActionButton.large] 的默认尺寸约束。

### mouseCursor

{@macro material_ui.RawMaterialButton.mouseCursor}

如果指定，则覆盖 [FloatingActionButton.mouseCursor] 的默认值。

### shape

悬浮操作按钮的 [Material] 所使用的形状。

### sizeConstraints

覆盖 [FloatingActionButton] 的默认尺寸约束。

### smallSizeConstraints

覆盖 [FloatingActionButton.small] 的默认尺寸约束。

### splashColor

此 [FloatingActionButton] 的 [InkWell] 所使用的水波纹颜色。

## 实例方法

### copyWith

```dart
FloatingActionButtonThemeData copyWith({
  Color? foregroundColor,
  Color? backgroundColor,
  Color? focusColor,
  Color? hoverColor,
  Color? splashColor,
  double? elevation,
  double? focusElevation,
  double? hoverElevation,
  double? disabledElevation,
  double? highlightElevation,
  ShapeBorder? shape,
  bool? enableFeedback,
  double? iconSize,
  BoxConstraints? sizeConstraints,
  BoxConstraints? smallSizeConstraints,
  BoxConstraints? largeSizeConstraints,
  BoxConstraints? extendedSizeConstraints,
  double? extendedIconLabelSpacing,
  EdgeInsetsGeometry? extendedPadding,
  TextStyle? extendedTextStyle,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
})
```

创建此对象的一个副本，并将给定字段替换为新值。
