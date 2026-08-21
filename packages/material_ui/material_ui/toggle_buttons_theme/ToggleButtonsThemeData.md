---
title: ToggleButtonsThemeData
slug: ToggleButtonsThemeData-class
---

为后代 [ToggleButtons] 组件定义默认属性值。

后代组件通过 [ToggleButtonsTheme.of] 获取当前的 [ToggleButtonsThemeData] 对象。可以使用 [ToggleButtonsThemeData.copyWith] 定制 [ToggleButtonsThemeData] 实例。

通常会通过 [ThemeData.toggleButtonsTheme] 将 [ToggleButtonsThemeData] 指定为整体 [Theme] 的一部分。

另请参阅：

- [ToggleButtonsTheme]，描述切换按钮主题的实际配置。

## 构造函数

### new

```dart
const ToggleButtonsThemeData({
  TextStyle? textStyle,
  BoxConstraints? constraints,
  Color? color,
  Color? selectedColor,
  Color? disabledColor,
  Color? fillColor,
  Color? focusColor,
  Color? highlightColor,
  Color? hoverColor,
  Color? splashColor,
  Color? borderColor,
  Color? selectedBorderColor,
  Color? disabledBorderColor,
  BorderRadius? borderRadius,
  double? borderWidth,
})
```

创建用于配置 [ToggleButtons] 的一组颜色和边框属性。

## 静态方法

### lerp

```dart
ToggleButtonsThemeData? lerp(
  ToggleButtonsThemeData? a,
  ToggleButtonsThemeData? b,
  double t,
)
```

在两个切换按钮主题之间进行线性插值。

## 实例属性

### borderColor

切换按钮处于启用状态时显示的边框颜色。

### borderRadius

边框圆角的半径。

### borderWidth

环绕每个切换按钮的边框宽度。

此设置既适用于外围较大的边框，也适用于各切换按钮之间的分隔边框。

要渲染一条发丝边框（1 个物理像素），可将 borderWidth 设为 0.0。关于发丝边框的更多详情，请参阅 [BorderSide.width]。

### color

切换按钮处于启用状态时，后代 [Text] 和 [Icon] 组件使用的颜色。

### constraints

定义按钮的尺寸。

通常用于约束按钮的最小尺寸。

### disabledBorderColor

切换按钮处于禁用状态时显示的边框颜色。

### disabledColor

切换按钮处于禁用状态时，后代 [Text] 和 [Icon] 组件使用的颜色。

### fillColor

选中切换按钮的填充颜色。

### focusColor

按钮获得输入焦点时用于填充的颜色。

### highlightColor

切换按钮 [InkWell] 的高亮颜色。

### hoverColor

指针悬停在切换按钮上时用于填充的颜色。

### selectedBorderColor

切换按钮被选中时显示的边框颜色。

### selectedColor

切换按钮被选中时，后代 [Text] 和 [Icon] 组件使用的颜色。

### splashColor

切换按钮 [InkWell] 的水波纹颜色。

### textStyle

[ToggleButtons.children] 的默认文本样式。

[TextStyle.color] 会被忽略，并根据按钮处于激活、选中或禁用状态，分别替换为 [color]、[selectedColor] 或 [disabledColor]。

## 实例方法

### copyWith

```dart
ToggleButtonsThemeData copyWith({
  TextStyle? textStyle,
  BoxConstraints? constraints,
  Color? color,
  Color? selectedColor,
  Color? disabledColor,
  Color? fillColor,
  Color? focusColor,
  Color? highlightColor,
  Color? hoverColor,
  Color? splashColor,
  Color? borderColor,
  Color? selectedBorderColor,
  Color? disabledBorderColor,
  BorderRadius? borderRadius,
  double? borderWidth,
})
```

创建此对象的一份副本，但给定字段已替换为新值。
