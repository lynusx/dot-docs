---
title: InputDecorationThemeData
slug: InputDecorationThemeData-class
---

定义 [InputDecorator] 的默认外观。

后代组件通过 [InputDecorationTheme.of] 获取当前主题的 [InputDecorationThemeData]。当组件使用 [InputDecorationTheme.of] 时，如果主题之后发生变化，组件会自动重建。

[InputDecoration.applyDefaults] 方法用于将输入装饰主题与 [InputDecoration] 对象组合。

另请参阅：

- [ThemeData.inputDecorationTheme]，将输入装饰主题指定为整体 Material 主题的一部分。

## 构造函数

### new

```dart
const InputDecorationThemeData({
  TextStyle? labelStyle,
  TextStyle? floatingLabelStyle,
  TextStyle? helperStyle,
  int? helperMaxLines,
  TextStyle? hintStyle,
  Duration? hintFadeDuration,
  int? hintMaxLines,
  TextStyle? errorStyle,
  int? errorMaxLines,
  FloatingLabelBehavior floatingLabelBehavior = FloatingLabelBehavior.auto,
  FloatingLabelAlignment floatingLabelAlignment =
      FloatingLabelAlignment.start,
  bool isDense = false,
  EdgeInsetsGeometry? contentPadding,
  bool isCollapsed = false,
  Color? iconColor,
  TextStyle? prefixStyle,
  Color? prefixIconColor,
  BoxConstraints? prefixIconConstraints,
  TextStyle? suffixStyle,
  Color? suffixIconColor,
  BoxConstraints? suffixIconConstraints,
  TextStyle? counterStyle,
  bool filled = false,
  Color? fillColor,
  BorderSide? activeIndicatorBorder,
  BorderSide? outlineBorder,
  Color? focusColor,
  Color? hoverColor,
  InputBorder? errorBorder,
  InputBorder? focusedBorder,
  InputBorder? focusedErrorBorder,
  InputBorder? disabledBorder,
  InputBorder? enabledBorder,
  InputBorder? border,
  bool alignLabelWithHint = false,
  BoxConstraints? constraints,
  VisualDensity? visualDensity,
})
```

创建一个 [InputDecorationThemeData]，可用于覆盖 [InputDecorationTheme] 组件中的默认属性。

## 实例属性

### activeIndicatorBorder

带有 `color` 和 `weight` 的 UnderlineInputBorder 的边框边。

### alignLabelWithHint

通常在 [InputDecorator] 包含一个多行 [TextField]（[TextField.maxLines] 为 null 或大于 1）时设为 true，用于覆盖将标签与 [TextField] 中心对齐的默认行为。

### border

围绕装饰容器绘制的边框形状。

如果 [border] 是 [WidgetStateInputBorder]，则实际生效的边框可能取决于 [WidgetState.focused] 状态，即 [TextField] 是否获得了焦点。

装饰容器是指当 [filled] 为 true 时被填充、并按 [border] 绘制边框的区域。该区域与 [InputDecoration.icon] 相邻，且位于包含 [InputDecoration.helperText]、[InputDecoration.errorText] 和 [InputDecoration.counterText] 的组件上方。

边框的边界，即 `border.getOuterPath()` 的值，定义了要填充的区域。

此属性仅在未指定相应的 [errorBorder]、[focusedBorder]、[focusedErrorBorder]、[disabledBorder] 或 [enabledBorder] 时使用。此边框的 [InputBorder.borderSide] 属性由 InputDecorator 根据 [InputDecoration.errorText]、[InputDecoration.enabled]、[InputDecorator.isFocused] 的值以及当前 [Theme] 进行配置。

通常为 [UnderlineInputBorder] 或 [OutlineInputBorder] 之一。如果为 null，InputDecorator 的默认值为 `const UnderlineInputBorder()`。

另请参阅：

- [InputBorder.none]，不绘制边框。
- [UnderlineInputBorder]，在输入装饰容器底部绘制一条水平线。
- [OutlineInputBorder]，一种 [InputDecorator] 边框，在输入装饰容器周围绘制圆角矩形。

### constraints

定义 [InputDecorator] 的最小和最大尺寸。

通常，装饰器会填满其可用的水平空间。对于更大的屏幕，将最大宽度限制在给定值可能有用，这样它就不会填满整个屏幕。此属性可用于控制装饰器在其可用空间内的大小。

如果为 null，则装饰器会填满可用宽度，高度根据文字大小自动确定。

另请参阅：

- [InputDecoration.constraints]，可为给定的装饰器覆盖此设置。

### contentPadding

输入装饰容器的内边距。

装饰容器是指当 [InputDecoration.filled] 为 true 时被填充、并按 [border] 绘制边框的区域。该区域与 [InputDecoration.icon] 相邻，位于 [InputDecoration.icon] 上方，也位于包含 [InputDecoration.helperText]、[InputDecoration.errorText] 和 [InputDecoration.counterText] 的组件上方。

默认情况下，[contentPadding] 会反映 [visualDensity]、[isDense] 以及 [border] 的类型。如果 [isCollapsed] 为 true，则 [contentPadding] 为 [EdgeInsets.zero]。

### counterStyle

用于 [InputDecoration.counterText] 的样式。

如果 [counterStyle] 是 [WidgetStateTextStyle]，则实际生效的文字样式可能取决于 [WidgetState.focused] 状态，即 [TextField] 是否获得了焦点。

如果为 null，则默认使用 [helperStyle]。

### disabledBorder

当 [InputDecorator] 被禁用且未显示错误时展示的边框。

另请参阅：

- [InputDecoration.enabled]，如果 [InputDecorator] 被禁用，则此值为 false。
- [InputDecoration.errorText]，[InputDecorator] 显示的错误信息（如果不为 null）。
- [border]，描述 [InputDecorator] 边框出现的位置。
- [UnderlineInputBorder]，一种 [InputDecorator] 边框，在输入装饰容器底部绘制一条水平线。
- [OutlineInputBorder]，一种 [InputDecorator] 边框，在输入装饰容器周围绘制圆角矩形。
- [InputBorder.none]，不绘制边框。
- [errorBorder]，在 [InputDecorator.isFocused] 为 false 且 [InputDecoration.errorText] 不为 null 时显示。
- [focusedBorder]，在 [InputDecorator.isFocused] 为 true 且 [InputDecoration.errorText] 为 null 时显示。
- [focusedErrorBorder]，在 [InputDecorator.isFocused] 为 true 且 [InputDecoration.errorText] 不为 null 时显示。
- [enabledBorder]，在 [InputDecoration.enabled] 为 true 且 [InputDecoration.errorText] 为 null 时显示。

### enabledBorder

当 [InputDecorator] 被启用且未显示错误时展示的边框。

另请参阅：

- [InputDecoration.enabled]，如果 [InputDecorator] 被禁用，则此值为 false。
- [InputDecoration.errorText]，[InputDecorator] 显示的错误信息（如果不为 null）。
- [border]，描述 [InputDecorator] 边框出现的位置。
- [UnderlineInputBorder]，一种 [InputDecorator] 边框，在输入装饰容器底部绘制一条水平线。
- [OutlineInputBorder]，一种 [InputDecorator] 边框，在输入装饰容器周围绘制圆角矩形。
- [InputBorder.none]，不绘制边框。
- [errorBorder]，在 [InputDecorator.isFocused] 为 false 且 [InputDecoration.errorText] 不为 null 时显示。
- [focusedBorder]，在 [InputDecorator.isFocused] 为 true 且 [InputDecoration.errorText] 为 null 时显示。
- [focusedErrorBorder]，在 [InputDecorator.isFocused] 为 true 且 [InputDecoration.errorText] 不为 null 时显示。
- [disabledBorder]，在 [InputDecoration.enabled] 为 false 且 [InputDecoration.errorText] 为 null 时显示。

### errorBorder

当 [InputDecorator] 未获得焦点且正显示错误时展示的边框。

另请参阅：

- [InputDecorator.isFocused]，如果 [InputDecorator] 的子组件获得了焦点，则此值为 true。
- [InputDecoration.errorText]，[InputDecorator] 显示的错误信息（如果不为 null）。
- [border]，描述 [InputDecorator] 边框出现的位置。
- [UnderlineInputBorder]，一种 [InputDecorator] 边框，在输入装饰容器底部绘制一条水平线。
- [OutlineInputBorder]，一种 [InputDecorator] 边框，在输入装饰容器周围绘制圆角矩形。
- [InputBorder.none]，不绘制边框。
- [focusedBorder]，在 [InputDecorator.isFocused] 为 true 且 [InputDecoration.errorText] 为 null 时显示。
- [focusedErrorBorder]，在 [InputDecorator.isFocused] 为 true 且 [InputDecoration.errorText] 不为 null 时显示。
- [disabledBorder]，在 [InputDecoration.enabled] 为 false 且 [InputDecoration.errorText] 为 null 时显示。
- [enabledBorder]，在 [InputDecoration.enabled] 为 true 且 [InputDecoration.errorText] 为 null 时显示。

### errorMaxLines

[InputDecoration.errorText] 可占用的最大行数。

默认值为 null，这意味着 [InputDecoration.errorText] 将被限制为一行，并使用 [TextOverflow.ellipsis] 省略溢出内容。

此值会传给用于显示错误信息的 [Text] 组件的 [Text.maxLines] 属性。

另请参阅：

- [helperMaxLines]，与之等效，但用于 [InputDecoration.helperText]。

### errorStyle

{@macro material_ui.inputDecoration.errorStyle}

### fillColor

当 [filled] 为 true 时，用于填充装饰容器的颜色。

默认情况下，fillColor 基于当前的 [Theme]。

装饰容器是由边框的 [InputBorder.getOuterPath] 定义的区域，当 [filled] 为 true 时会被填充，并按 [border] 绘制边框。

### filled

如果为 true，则装饰容器会使用 [fillColor] 填充。

通常在 [border] 为 [UnderlineInputBorder] 时将此字段设为 true。

装饰容器是由边框的 [InputBorder.getOuterPath] 定义的区域，当 [filled] 为 true 时会被填充，并按 [border] 绘制边框。

此属性默认为 false。

### floatingLabelAlignment

{@macro material_ui.inputDecoration.floatingLabelAlignment}

默认值为 [FloatingLabelAlignment.start]。

### floatingLabelBehavior

{@macro material_ui.inputDecoration.floatingLabelBehavior}

默认值为 [FloatingLabelBehavior.auto]。

### floatingLabelStyle

{@macro material_ui.inputDecoration.floatingLabelStyle}

### focusColor

当 [filled] 为 true 且容器获得输入焦点时，与装饰 [fillColor] 混合的颜色。

默认情况下，[focusColor] 基于当前的 [Theme]。

装饰容器是由边框的 [InputBorder.getOuterPath] 定义的区域，当 [filled] 为 true 时会被填充，并按 [border] 绘制边框。

### focusedBorder

当 [InputDecorator] 获得焦点且未显示错误时展示的边框。

另请参阅：

- [InputDecorator.isFocused]，如果 [InputDecorator] 的子组件获得了焦点，则此值为 true。
- [InputDecoration.errorText]，[InputDecorator] 显示的错误信息（如果不为 null）。
- [border]，描述 [InputDecorator] 边框出现的位置。
- [UnderlineInputBorder]，一种 [InputDecorator] 边框，在输入装饰容器底部绘制一条水平线。
- [OutlineInputBorder]，一种 [InputDecorator] 边框，在输入装饰容器周围绘制圆角矩形。
- [InputBorder.none]，不绘制边框。
- [errorBorder]，在 [InputDecorator.isFocused] 为 false 且 [InputDecoration.errorText] 不为 null 时显示。
- [focusedErrorBorder]，在 [InputDecorator.isFocused] 为 true 且 [InputDecoration.errorText] 不为 null 时显示。
- [disabledBorder]，在 [InputDecoration.enabled] 为 false 且 [InputDecoration.errorText] 为 null 时显示。
- [enabledBorder]，在 [InputDecoration.enabled] 为 true 且 [InputDecoration.errorText] 为 null 时显示。

### focusedErrorBorder

当 [InputDecorator] 获得焦点且正显示错误时展示的边框。

另请参阅：

- [InputDecorator.isFocused]，如果 [InputDecorator] 的子组件获得了焦点，则此值为 true。
- [InputDecoration.errorText]，[InputDecorator] 显示的错误信息（如果不为 null）。
- [border]，描述 [InputDecorator] 边框出现的位置。
- [UnderlineInputBorder]，一种 [InputDecorator] 边框，在输入装饰容器底部绘制一条水平线。
- [OutlineInputBorder]，一种 [InputDecorator] 边框，在输入装饰容器周围绘制圆角矩形。
- [InputBorder.none]，不绘制边框。
- [errorBorder]，在 [InputDecorator.isFocused] 为 false 且 [InputDecoration.errorText] 不为 null 时显示。
- [focusedBorder]，在 [InputDecorator.isFocused] 为 true 且 [InputDecoration.errorText] 为 null 时显示。
- [disabledBorder]，在 [InputDecoration.enabled] 为 false 且 [InputDecoration.errorText] 为 null 时显示。
- [enabledBorder]，在 [InputDecoration.enabled] 为 true 且 [InputDecoration.errorText] 为 null 时显示。

### helperMaxLines

[InputDecoration.helperText] 可占用的最大行数。

默认值为 null，这意味着 [InputDecoration.helperText] 将被限制为一行，并使用 [TextOverflow.ellipsis] 省略溢出内容。

此值会传给用于显示辅助文字的 [Text] 组件的 [Text.maxLines] 属性。

另请参阅：

- [errorMaxLines]，与之等效，但用于 [InputDecoration.errorText]。

### helperStyle

用于 [InputDecoration.helperText] 的样式。

如果 [helperStyle] 是 [WidgetStateTextStyle]，则实际生效的文字样式可能取决于 [WidgetState.focused] 状态，即 [TextField] 是否获得了焦点。

### hintFadeDuration

[InputDecoration.hintText] 淡入和淡出动画的持续时间。

### hintMaxLines

[InputDecoration.hintText] 可占用的最大行数。

默认值为 null，这意味着 [InputDecoration.hintText] 将被限制为一行，并使用 [TextOverflow.ellipsis] 省略溢出内容。

此值会传给用于显示提示文字的 [Text] 组件的 [Text.maxLines] 属性。

### hintStyle

用于 [InputDecoration.hintText] 的样式。

如果 [hintStyle] 是 [WidgetStateTextStyle]，则实际生效的文字样式可能取决于 [WidgetState.focused] 状态，即 [TextField] 是否获得了焦点。

当 [InputDecoration.labelText] 显示在输入框上方（即屏幕上与输入框中可输入文字相同的位置）时，也会用于该标签文字。

如果为 null，则默认使用一个由输入框的基础 [TextStyle] 和当前 [Theme] 推导出的值。

### hoverColor

当装饰被鼠标指针悬停时，与装饰 [fillColor] 混合的颜色。

默认情况下，[hoverColor] 基于当前的 [Theme]。

装饰容器是由边框的 [InputBorder.getOuterPath] 定义的区域，当 [filled] 为 true 时会被填充，并按 [border] 绘制边框。

即使 [filled] 为 false，容器在被悬停时也会被填充。

### iconColor

用于 [InputDecoration.icon] 的颜色。

如果 [iconColor] 是 [WidgetStateColor]，则实际生效的颜色可能取决于 [WidgetState.focused] 状态，即 [TextField] 是否获得了焦点。

如果为 null，则默认使用 [ColorScheme.primary]。

### isCollapsed

装饰是否与输入框大小相同。

折叠（collapsed）的装饰不能有 [InputDecoration.labelText]、[InputDecoration.errorText] 或 [InputDecoration.icon]。

### isDense

输入装饰器的子组件是否属于紧凑型表单的一部分（即占用更少的垂直空间）。

默认值为 false。

### labelStyle

{@macro material_ui.inputDecoration.labelStyle}

### outlineBorder

带有 `color` 和 `weight` 的 OutlineInputBorder 的边框边。

### prefixIconColor

用于 [InputDecoration.prefixIcon] 的颜色。

如果 [prefixIconColor] 是 [WidgetStateColor]，则实际生效的颜色可能取决于 [WidgetState.focused] 状态，即 [TextField] 是否获得了焦点。

如果为 null，则默认使用 [ColorScheme.primary]。

### prefixIconConstraints

用于 [InputDecoration.prefixIconConstraints] 的约束。

此属性可用于修改包裹 [InputDecoration.prefixIcon] 的 [BoxConstraints]。

当需要将装饰的高度设置得比最小可点击高度（在视觉密度为 [VisualDensity.standard] 时为 48px）更小时，此属性尤其有用。可以通过将 [isDense] 设为 true，并将约束的最小高度和宽度设为小于最小可点击尺寸的值来实现。

如果为 null，则使用最小宽度和高度均为 48px 的 [BoxConstraints]。

### prefixStyle

用于 [InputDecoration.prefixText] 的样式。

如果 [prefixStyle] 是 [WidgetStateTextStyle]，则实际生效的文字样式可能取决于 [WidgetState.focused] 状态，即 [TextField] 是否获得了焦点。

如果为 null，则默认使用 [hintStyle]。

### suffixIconColor

用于 [InputDecoration.suffixIcon] 的颜色。

如果 [suffixIconColor] 是 [WidgetStateColor]，则实际生效的颜色可能取决于 [WidgetState.focused] 状态，即 [TextField] 是否获得了焦点。

如果为 null，则默认使用 [ColorScheme.primary]。

### suffixIconConstraints

用于 [InputDecoration.suffixIconConstraints] 的约束。

此属性可用于修改包裹 [InputDecoration.suffixIcon] 的 [BoxConstraints]。

当需要将装饰的高度设置得比最小可点击高度（在视觉密度为 [VisualDensity.standard] 时为 48px）更小时，此属性尤其有用。可以通过将 [isDense] 设为 true，并将约束的最小高度和宽度设为小于最小可点击尺寸的值来实现。

如果为 null，则使用最小宽度和高度均为 48px 的 [BoxConstraints]。

### suffixStyle

用于 [InputDecoration.suffixText] 的样式。

如果 [suffixStyle] 是 [WidgetStateTextStyle]，则实际生效的颜色可能取决于 [WidgetState.focused] 状态，即 [TextField] 是否获得了焦点。

如果为 null，则默认使用 [hintStyle]。

### visualDensity

定义装饰布局的紧凑程度。

默认或用户指定的 [contentPadding] 的垂直部分会根据 [visualDensity] 自动调整。

当视觉密度为 [VisualDensity.compact] 时，[contentPadding] 的垂直部分会减少 8 像素。

当视觉密度为 [VisualDensity.comfortable] 时，[contentPadding] 的垂直部分会减少 4 像素。

当视觉密度为 [VisualDensity.standard] 时，[contentPadding] 的垂直部分不会改变。

如果为 null，则默认使用 [ThemeData.visualDensity]。

另请参阅：

- [ThemeData.visualDensity]，用于为 [Theme] 内的所有组件指定 [visualDensity]。
- [InputDecoration.visualDensity]，可为给定的装饰器覆盖此设置。

## 实例方法

### copyWith

```dart
InputDecorationThemeData copyWith({
  TextStyle? labelStyle,
  TextStyle? floatingLabelStyle,
  TextStyle? helperStyle,
  int? helperMaxLines,
  TextStyle? hintStyle,
  Duration? hintFadeDuration,
  int? hintMaxLines,
  TextStyle? errorStyle,
  int? errorMaxLines,
  FloatingLabelBehavior? floatingLabelBehavior,
  FloatingLabelAlignment? floatingLabelAlignment,
  bool? isDense,
  EdgeInsetsGeometry? contentPadding,
  bool? isCollapsed,
  Color? iconColor,
  TextStyle? prefixStyle,
  Color? prefixIconColor,
  BoxConstraints? prefixIconConstraints,
  TextStyle? suffixStyle,
  Color? suffixIconColor,
  BoxConstraints? suffixIconConstraints,
  TextStyle? counterStyle,
  bool? filled,
  Color? fillColor,
  BorderSide? activeIndicatorBorder,
  BorderSide? outlineBorder,
  Color? focusColor,
  Color? hoverColor,
  InputBorder? errorBorder,
  InputBorder? focusedBorder,
  InputBorder? focusedErrorBorder,
  InputBorder? disabledBorder,
  InputBorder? enabledBorder,
  InputBorder? border,
  bool? alignLabelWithHint,
  BoxConstraints? constraints,
  VisualDensity? visualDensity,
})
```

创建此对象的副本，并将给定字段替换为新值。

### merge

```dart
InputDecorationThemeData merge(InputDecorationThemeData? other)
```

返回此 InputDecorationThemeData 的副本，其中给定 InputDecorationThemeData 里的非空字段会覆盖此 InputDecorationThemeData 中相应的可空字段。

InputDecorationThemeData 中的非可空字段（例如 [floatingLabelBehavior]、[isDense]、[isCollapsed]、[filled] 和 [alignLabelWithHint]）不能被覆盖。

换言之，提供的 [InputDecorationThemeData] 的字段会用于填充此 InputDecorationThemeData 中未指定的可空字段。
