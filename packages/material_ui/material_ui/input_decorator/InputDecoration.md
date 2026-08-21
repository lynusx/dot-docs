---
title: InputDecoration
slug: InputDecoration-class
---

用于装饰 Material Design 文本字段的边框、标签、图标和样式。

[TextField] 和 [InputDecorator] 类使用 [InputDecoration] 对象来描述它们的装饰。（实际上，此类只是 [InputDecorator] 的配置，真正完成所有繁重工作的是 [InputDecorator]。）

<callout-box>

此示例展示了如何使用 `InputDecorator` 为 `TextField` 设置样式。该 TextField 在输入区域左侧显示一个"发送消息"图标，输入区域四周被边框包围。它在输入区域内显示 `hintText`，以帮助用户理解需要输入什么内容。它在输入区域下方显示 `helperText` 和 `counterText`。

![](https://flutter.github.io/assets-for-api-docs/assets/material/input_decoration.png)

{@macro material_ui.dartpad_guide}

{@example /example/lib/input_decorator/input_decoration.0.dart#body}

</callout-box>

<callout-box>

此示例展示了如何使用 `InputDecorator` 为"折叠（collapsed）"的 `TextField` 设置样式。折叠的 `TextField` 会用边框包围提示文字和输入区域，但不会在它们周围添加内边距。

![](https://flutter.github.io/assets-for-api-docs/assets/material/input_decoration_collapsed.png)

{@macro material_ui.dartpad_guide}

{@example /example/lib/input_decorator/input_decoration.1.dart#body}

</callout-box>

<callout-box>

此示例展示了如何创建一个带有提示文字、四周红色边框和错误信息的 `TextField`。要显示红色边框和错误信息，请为 [InputDecoration] 构造函数提供 `errorText`。

![](https://flutter.github.io/assets-for-api-docs/assets/material/input_decoration_error.png)

{@macro material_ui.dartpad_guide}

{@example /example/lib/input_decorator/input_decoration.2.dart#body}

</callout-box>

<callout-box>

此示例展示了如何为 `TextField` 设置圆角边框，并在输入区域前后添加额外文字。它在输入区域前显示"Prefix"，在输入区域后显示"Suffix"。

![](https://flutter.github.io/assets-for-api-docs/assets/material/input_decoration_prefix_suffix.png)

{@macro material_ui.dartpad_guide}

{@example /example/lib/input_decorator/input_decoration.3.dart#body}

</callout-box>

<callout-box>

此示例展示了如何为 `TextField` 设置一个会根据 `WidgetState` 改变颜色的 prefixIcon。默认颜色为灰色，获得焦点时变为绿色。

{@macro material_ui.dartpad_guide}

{@example /example/lib/input_decorator/input_decoration.widget_state.0.dart#body}

</callout-box>

<callout-box>

此示例展示了如何通过 `ThemeData` 为 `TextField` 设置一个会根据 `WidgetState` 改变颜色的 prefixIcon。默认颜色为灰色，获得焦点时变为蓝色，处于错误状态时变为红色。

{@macro material_ui.dartpad_guide}

{@example /example/lib/input_decorator/input_decoration.widget_state.1.dart#body}

</callout-box>

另请参阅：

- [TextField]，使用 [InputDecoration] 的文本输入组件。
- [InputDecorator]，在输入子组件周围绘制 [InputDecoration] 的组件。
- [Decoration] 和 [DecoratedBox]，用于在子组件周围绘制边框和背景。

## 构造函数

### new

```dart
const InputDecoration({
  Widget? icon,
  Color? iconColor,
  Widget? label,
  String? labelText,
  TextStyle? labelStyle,
  TextStyle? floatingLabelStyle,
  Widget? helper,
  String? helperText,
  TextStyle? helperStyle,
  int? helperMaxLines,
  String? hintText,
  Widget? hint,
  TextStyle? hintStyle,
  TextDirection? hintTextDirection,
  int? hintMaxLines,
  Duration? hintFadeDuration,
  bool maintainHintHeight = true,
  bool maintainHintSize = true,
  bool maintainLabelSize = false,
  Widget? error,
  String? errorText,
  TextStyle? errorStyle,
  int? errorMaxLines,
  FloatingLabelBehavior? floatingLabelBehavior,
  FloatingLabelAlignment? floatingLabelAlignment,
  bool? isCollapsed,
  bool? isDense,
  EdgeInsetsGeometry? contentPadding,
  Widget? prefixIcon,
  BoxConstraints? prefixIconConstraints,
  Widget? prefix,
  String? prefixText,
  TextStyle? prefixStyle,
  Color? prefixIconColor,
  Widget? suffixIcon,
  Widget? suffix,
  String? suffixText,
  TextStyle? suffixStyle,
  Color? suffixIconColor,
  BoxConstraints? suffixIconConstraints,
  Widget? counter,
  String? counterText,
  TextStyle? counterStyle,
  bool? filled,
  Color? fillColor,
  Color? focusColor,
  Color? hoverColor,
  InputBorder? errorBorder,
  InputBorder? focusedBorder,
  InputBorder? focusedErrorBorder,
  InputBorder? disabledBorder,
  InputBorder? enabledBorder,
  InputBorder? border,
  bool enabled = true,
  String? semanticCounterText,
  bool? alignLabelWithHint,
  BoxConstraints? constraints,
  VisualDensity? visualDensity,
})
```

创建一组用于装饰 Material Design 文本字段的边框、标签、图标和样式。

除非由环境 [InputDecorationThemeData] 指定，否则 [InputDecorator] 默认将 [isDense] 设为 false，将 [filled] 设为 false。默认边框是 [UnderlineInputBorder] 的实例。如果 [border] 为 [InputBorder.none]，则不绘制边框。

[prefix] 和 [prefixText] 只能指定其中一个。

同样，[suffix] 和 [suffixText] 也只能指定其中一个。

### collapsed

```dart
const InputDecoration.collapsed({
  required String? hintText,
  @Deprecated(
    'Invalid parameter because a collapsed decoration has no label. '
    'This feature was deprecated after v3.24.0-0.1.pre.',
  )
  FloatingLabelBehavior? floatingLabelBehavior,
  @Deprecated(
    'Invalid parameter because a collapsed decoration has no label. '
    'This feature was deprecated after v3.24.0-0.1.pre.',
  )
  FloatingLabelAlignment? floatingLabelAlignment,
  TextStyle? hintStyle,
  Widget? hint,
  TextDirection? hintTextDirection,
  int? hintMaxLines,
  Duration? hintFadeDuration,
  bool maintainHintHeight = true,
  bool maintainHintSize = true,
  bool maintainLabelSize = false,
  bool? filled = false,
  Color? fillColor,
  Color? focusColor,
  Color? hoverColor,
  InputBorder? border = InputBorder.none,
  bool enabled = true,
  BoxConstraints? constraints,
})
```

定义一个与输入字段大小相同的 [InputDecorator]。

此类型的输入装饰默认不包含边框。

折叠（collapsed）的装饰不能有 [labelText]、[errorText]、[counter]、[icon]，以及前缀和后缀。

将 [isCollapsed] 属性设为 true。将 [contentPadding] 属性设为 [EdgeInsets.zero]。

## 实例属性

### alignLabelWithHint

通常在 [InputDecorator] 包含一个多行 [TextField]（[TextField.maxLines] 为 null 或大于 1）时设为 true，用于覆盖将标签与 [TextField] 中心对齐的默认行为。

默认值为 false。

### border

围绕装饰容器绘制的边框形状。

如果 [border] 是 [WidgetStateInputBorder]，则实际生效的边框会在以下状态中被解析：

- [WidgetState.disabled]。
- [WidgetState.error]。
- [WidgetState.focused]。
- [WidgetState.hovered]。

如果 [border] 派生自 [InputBorder]，则该边框的 [InputBorder.borderSide]（即边框的颜色和宽度）会被覆盖，以反映输入装饰器的状态。只会使用边框的形状。如果需要为特定状态自定义 [BorderSide] 值，则必须设置全部五个边框——[errorBorder]、[focusedBorder]、[enabledBorder]、[disabledBorder]、[focusedErrorBorder]。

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

如果为 null，则使用环境 [InputDecorationThemeData.constraints]。如果该值也为 null，则装饰器会填满可用宽度，高度根据文字大小自动确定。

### contentPadding

输入装饰容器的内边距。

{@macro material_ui.input_decorator.container_description}

默认情况下，[contentPadding] 会反映 [isDense] 以及 [border] 的类型。

如果 [isCollapsed] 为 true，则 [contentPadding] 为 [EdgeInsets.zero]。

### Material 3 默认内容内边距

如果 [border] 的 `isOutline` 属性为 false 且 [filled] 为 true，则当 [isDense] 为 true 时 [contentPadding] 为 `EdgeInsets.fromLTRB(12, 4, 12, 4)`，当 [isDense] 为 false 时为 `EdgeInsets.fromLTRB(12, 8, 12, 8)`。

如果 [border] 的 `isOutline` 属性为 false 且 [filled] 为 false，则当 [isDense] 为 true 时 [contentPadding] 为 `EdgeInsets.fromLTRB(0, 4, 0, 4)`，当 [isDense] 为 false 时为 `EdgeInsets.fromLTRB(0, 8, 0, 8)`。

如果 [border] 的 `isOutline` 属性为 true，则当 [isDense] 为 true 时 [contentPadding] 为 `EdgeInsets.fromLTRB(12, 16, 12, 8)`，当 [isDense] 为 false 时为 `EdgeInsets.fromLTRB(12, 20, 12, 12)`。

### Material 2 默认内容内边距

如果 [border] 的 `isOutline` 属性为 false 且 [filled] 为 true，则当 [isDense] 为 true 时 [contentPadding] 为 `EdgeInsets.fromLTRB(12, 8, 12, 8)`，当 [isDense] 为 false 时为 `EdgeInsets.fromLTRB(12, 12, 12, 12)`。

如果 [border] 的 `isOutline` 属性为 false 且 [filled] 为 false，则当 [isDense] 为 true 时 [contentPadding] 为 `EdgeInsets.fromLTRB(0, 8, 0, 8)`，当 [isDense] 为 false 时为 `EdgeInsets.fromLTRB(0, 12, 0, 12)`。

如果 [border] 的 `isOutline` 属性为 true，则当 [isDense] 为 true 时 [contentPadding] 为 `EdgeInsets.fromLTRB(12, 20, 12, 12)`，当 [isDense] 为 false 时为 `EdgeInsets.fromLTRB(12, 24, 12, 16)`。

### counter

可选的自定义计数器组件，用于替代 [counterText] 原本占据的位置。如果此属性不为 null，则会忽略 [counterText]。

### counterStyle

用于 [counterText] 的样式。

如果 [counterStyle] 是 [WidgetStateTextStyle]，则实际生效的文字样式可能取决于 [WidgetState.focused] 状态，即 [TextField] 是否获得了焦点。

如果为 null，则默认使用 [helperStyle]。

### counterText

可选的字符计数文字，显示在下方一行。

使用 [counterStyle] 渲染。如果 [counterStyle] 为 null，则使用 [helperStyle]。

可以通过提供 [semanticCounterText] 来替换其语义标签。

如果为 null 或空字符串，且未指定 [counter]，则计数器所在位置不会显示任何内容。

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

### enabled

如果为 false，则视觉元素（包括 [helperText]、[errorText] 和 [counterText]）的不透明度会降低。

此属性默认为 true。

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

### error

可选组件，显示在 [InputDecorator.child] 和边框下方。

如果不为 null，边框颜色会以动画形式变为红色，且不显示 [helperText]。

[error] 和 [errorText] 只能指定其中一个。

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

[errorText] 可占用的最大行数。

默认值为 null，这意味着 [errorText] 中的软换行会以省略号截断，而硬换行会被保留。例如，超出字段宽度的 [errorText] 会以省略号截断；但带有显式换行符（\n）的 [errorText] 会显示为多行。

要让较长的 [errorText] 换行，可以设置 [errorMaxLines]，或使用更灵活的 [error]，例如将其设为具有特定溢出值的 [Text] 组件。

此值会传给用于显示错误信息的 [Text] 组件的 [Text.maxLines] 属性。

另请参阅：

- [helperMaxLines]，与之等效，但用于 [helperText]。

### errorStyle

{@template material_ui.inputDecoration.errorStyle}
用于 [InputDecoration.errorText] 的样式。

如果为 null，则默认使用一个由输入框的基础 [TextStyle] 和当前 [Theme] 推导出的值。

默认情况下，如果 [InputDecoration.errorText] 不为 null，[InputDecoration] 的标签会使用此样式的颜色。有关在指定这些样式时如何复现此行为，请参阅 [InputDecoration.labelStyle] 或 [InputDecoration.floatingLabelStyle]。
{@endtemplate}

### errorText

显示在 [InputDecorator.child] 和边框下方的文字。

如果不为 null，边框颜色会以动画形式变为红色，且不显示 [helperText]。

在 [TextFormField] 中，如果 [TextFormField.validator] 返回的值不为 null，则会覆盖此属性。

如果需要更复杂的错误信息，请考虑改用 [error]。

[error] 和 [errorText] 只能指定其中一个。

### fillColor

装饰容器颜色的基础填充色。

当 [InputDecorator.isHovering] 为 true 时，[hoverColor] 也会混合进最终的填充色中。

默认情况下，[fillColor] 基于当前的 [InputDecorationThemeData.fillColor]。

{@macro material_ui.input_decorator.container_description}

### filled

如果为 true，则装饰容器会使用 [fillColor] 填充。

当 [InputDecorator.isHovering] 为 true 时，[hoverColor] 也会混合进最终的填充色中。

通常在 [border] 为 [UnderlineInputBorder] 时将此字段设为 true。

{@template material_ui.input_decorator.container_description}
装饰容器是指当 [filled] 为 true 时被填充、并按 [border] 绘制边框的区域。该区域与 [icon] 相邻，且位于包含 [helperText]、[errorText] 和 [counterText] 的组件上方。
{@endtemplate}

此属性默认为 false。

### floatingLabelAlignment

{@template material_ui.inputDecoration.floatingLabelAlignment}
定义浮动标签应显示的**位置**。

[FloatingLabelAlignment.start] 会将浮动标签对齐到最左侧（当为 [TextDirection.ltr] 时）或最右侧（当为 [TextDirection.rtl] 时）的可能位置，即位于字段上方、与标签垂直相邻的位置。

[FloatingLabelAlignment.center] 会将浮动标签对齐到字段上方的中心位置。
{@endtemplate}

如果为 null，则使用 [InputDecorationThemeData.floatingLabelAlignment]。

另请参阅：

- [floatingLabelBehavior]，用于定义浮动标签应有的**行为方式**。

### floatingLabelBehavior

{@template material_ui.inputDecoration.floatingLabelBehavior}
定义浮动标签应有的**行为方式**。

当为 [FloatingLabelBehavior.auto] 时，标签只有在字段获得焦点或已有文字内容时才会浮动到顶部，否则会出现在字段内容所在的位置。

当为 [FloatingLabelBehavior.always] 时，标签会始终浮动在字段内容上方的顶部。

当为 [FloatingLabelBehavior.never] 时，标签会始终出现在空字段中内容所在的位置。
{@endtemplate}

如果为 null，则使用 [InputDecorationThemeData.floatingLabelBehavior]。

另请参阅：

- [floatingLabelAlignment]，用于定义浮动标签应显示的**位置**。

### floatingLabelStyle

{@template material_ui.inputDecoration.floatingLabelStyle}
当标签位于输入字段上方（即与其垂直相邻）时，用于 [InputDecoration.labelText] 的样式。

当 [InputDecoration.labelText] 位于输入字段内容位置上时，文字会改用 [labelStyle]。

如果 [floatingLabelStyle] 是 [WidgetStateTextStyle]，则实际生效的文字样式可能取决于 [WidgetState.focused] 状态，即 [TextField] 是否获得了焦点。

如果为 null，则默认使用 [labelStyle]。

指定此样式会覆盖 [InputDecoration] 将标签颜色变为 [InputDecoration.errorStyle] 颜色或 [ColorScheme.error] 的默认行为。

当输入字段获得焦点时，[InputDecoration.label] 的字号会缩小为原来的 75%。

<callout-box>

可以只覆盖错误状态下的标签样式，或只覆盖默认状态下的标签样式，也可以两者都覆盖。

在此示例中，[floatingLabelStyle] 使用一个 [WidgetStateProperty] 指定，该属性会解析出一个文字样式，其颜色取决于装饰器的错误状态。

{@macro material_ui.dartpad_guide}

{@example /example/lib/input_decorator/input_decoration.floating_label_style_error.0.dart#body}

</callout-box>
{@endtemplate}

### focusColor

当装饰容器获得输入焦点时的填充色。

默认情况下，[focusColor] 基于当前的 [InputDecorationThemeData.focusColor]。

[TextField] 和 [TextFormField] 会忽略此 [focusColor]，因为它们不会通过改变装饰容器颜色来响应焦点变化，而是通过将边框改为 [focusedBorder] 来响应，你可以更改该边框的颜色。

{@macro material_ui.input_decorator.container_description}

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

### helper

可选组件，显示在 [InputDecorator.child] 下方。

如果不为 null，[helper] 会显示在 [InputDecorator.child] 下方，与 [error] 位置相同。如果指定了非空的 [error] 或 [errorText] 值，则不会显示 [helper]。

<callout-box>

此示例展示了一个以 [Text.rich] 组件作为 [helper] 的 `TextField`。该组件包含具有不同样式的 [Text] 和 [Icon] 组件。

{@macro material_ui.dartpad_guide}

{@example /example/lib/input_decorator/input_decoration.helper.0.dart#body}

</callout-box>

[helper] 和 [helperText] 只能指定其中一个。

### helperMaxLines

[helperText] 可占用的最大行数。

默认值为 null，这意味着 [helperText] 中的软换行会以省略号截断，而硬换行会被保留。例如，超出字段宽度的 [helperText] 会以省略号截断；但带有显式换行符（\n）的 [helperText] 会显示为多行。

要让较长的 [helperText] 换行，可以设置 [helperMaxLines]，或使用更灵活的 [helper]，例如将其设为具有特定溢出值的 [Text] 组件。

此值会传给用于显示辅助文字的 [Text] 组件的 [Text.maxLines] 属性。

另请参阅：

- [errorMaxLines]，与之等效，但用于 [errorText]。

### helperStyle

用于 [helperText] 的样式。

如果 [helperStyle] 是 [WidgetStateTextStyle]，则实际生效的文字样式可能取决于 [WidgetState.focused] 状态，即 [TextField] 是否获得了焦点。

### helperText

提供关于 [InputDecorator.child] 值的上下文信息的文字，例如该值将如何被使用。

如果不为 null，此文字会显示在 [InputDecorator.child] 下方，与 [errorText] 位置相同。如果指定了非空的 [errorText] 值，则不会显示此辅助文字。

如果需要更复杂的辅助文字，请考虑改用 [helper]。

[helper] 和 [helperText] 只能指定其中一个。

### hint

用于代替 [hintText] 的组件。

[hintText] 和 [hint] 只能指定其中一个。

### hintFadeDuration

[hintText] 淡入和淡出动画的持续时间。

如果为 null，则默认使用 [InputDecorationThemeData.hintFadeDuration]。如果 [InputDecorationThemeData.hintFadeDuration] 也为 null，则默认为 20ms。

### hintMaxLines

[hintText] 可占用的最大行数。

默认值取自 [TextField.maxLines] 属性。

此值会传给用于显示提示文字的 [Text] 组件的 [Text.maxLines] 属性。当限制为单行时，使用 [TextOverflow.ellipsis] 处理溢出。

### hintStyle

用于 [hintText] 的样式。

如果 [hintStyle] 是 [WidgetStateTextStyle]，则实际生效的文字样式可能取决于 [WidgetState.focused] 状态，即 [TextField] 是否获得了焦点。

当 [labelText] 显示在输入字段内容位置上（即屏幕上与 [InputDecorator.child] 中可输入文字相同的位置）时，也会用于该标签。

如果为 null，则默认使用一个由输入框的基础 [TextStyle] 和当前 [Theme] 推导出的值。

### hintText

用于提示该字段接受何种输入的文字。

当 [InputDecorator.isEmpty] 为 true，且 (a) [labelText] 为 null 或 (b) 输入框获得焦点时，此文字会显示在 [InputDecorator.child] 内容位置上（即屏幕上与 [InputDecorator.child] 中可输入文字相同的位置）。

### hintTextDirection

用于 [hintText] 的文字方向。

如果为 null，则默认使用一个由输入字段的 [Directionality] 和当前 context 推导出的值。

### hoverColor

当鼠标悬停在容器上方时，装饰所显示高亮的颜色。

如果 [filled] 为 true，[hoverColor] 会与 [fillColor] 混合，填充装饰容器。

如果 [filled] 为 false 且 [InputDecorator.isFocused] 为 false，此颜色会叠加到 [enabledBorder] 的颜色之上。

默认情况下，[hoverColor] 基于当前的 [Theme]。

{@macro material_ui.input_decorator.container_description}

### icon

在输入字段之前、装饰容器之外显示的图标。

图标的大小和颜色会使用 [IconTheme] 自动配置，因此无需在图标组件中显式指定。

图标的尾部边缘会有 16dp 的内边距。

装饰容器是指当 [filled] 为 true 时被填充、并按 [border] 绘制边框的区域。该区域与 [icon] 相邻，且位于包含 [helperText]、[errorText] 和 [counterText] 的组件上方。

参见 [Icon]、[ImageIcon]。

### iconColor

[icon] 的颜色。

如果 [iconColor] 是 [WidgetStateColor]，则实际生效的颜色可能取决于 [WidgetState.focused] 状态，即 [TextField] 是否获得了焦点。

### isCollapsed

装饰是否与输入字段大小相同。

折叠（collapsed）的装饰不能有 [labelText]、[errorText]、[counter]、[icon]，以及前缀和后缀。

要创建折叠的输入装饰，请使用 [InputDecoration.collapsed]。

### isDense

[InputDecorator.child] 是否属于紧凑型表单的一部分（即占用更少的垂直空间）。

默认值为 false。

### label

描述输入字段的可选组件。

{@template material_ui.inputDecoration.label}
当输入字段为空且未获得焦点时，标签会显示在输入字段内容位置上（即屏幕上与输入字段中可输入文字相同的位置）。当输入字段获得焦点（或字段非空）时，根据 [floatingLabelAlignment] 的设置，标签会移动到字段上方，与之垂直相邻或位于字段中心位置。
{@endtemplate}

例如，此属性可用于为标签添加多种 [TextStyle]，而只支持单一 [TextStyle] 的 [labelText] 则无法做到这一点。

<callout-box>

此示例展示了一个以 [Text.rich] 组件作为 [label] 的 `TextField`。该组件包含多个具有不同 [TextStyle] 的 [Text] 组件。

{@macro material_ui.dartpad_guide}

{@example /example/lib/input_decorator/input_decoration.label.0.dart#body}

</callout-box>

[label] 和 [labelText] 只能指定其中一个。

### labelStyle

{@template material_ui.inputDecoration.labelStyle}
当标签位于输入字段内容位置上时，用于 [InputDecoration.labelText] 的样式。

如果 [labelStyle] 是 [WidgetStateTextStyle]，则实际生效的文字样式可能取决于 [WidgetState.focused] 状态，即 [TextField] 是否获得了焦点。

当 [InputDecoration.labelText] 位于输入字段上方（即与其垂直相邻）时，文字会改用 [floatingLabelStyle]。

如果为 null，则默认使用一个由输入框的基础 [TextStyle] 和当前 [Theme] 推导出的值。

指定此样式会覆盖 [InputDecoration] 将标签颜色变为 [InputDecoration.errorStyle] 颜色或 [ColorScheme.error] 的默认行为。

<callout-box>

可以只覆盖错误状态下的标签样式，或只覆盖默认状态下的标签样式，也可以两者都覆盖。

在此示例中，[labelStyle] 使用一个 [WidgetStateProperty] 指定，该属性会解析出一个文字样式，其颜色取决于装饰器的错误状态。

{@macro material_ui.dartpad_guide}

{@example /example/lib/input_decorator/input_decoration.label_style_error.0.dart#body}

</callout-box>
{@endtemplate}

### labelText

描述输入字段的可选文字。

{@macro material_ui.inputDecoration.label}

如果需要更复杂的标签，请考虑改用 [label]。[label] 和 [labelText] 只能指定其中一个。

### maintainHintHeight

即使 [hintText] 不可见，输入字段的高度是否应始终大于或等于 [hintText] 的高度。

如果此标志设为 false，[InputDecorator] 组件在布局时会忽略不可见的 [hintText]。

默认值为 true。

### maintainHintSize

即使 [hint] 或 [hintText] 不可见，输入字段的尺寸是否应始终大于或等于 [hint] 或 [hintText] 的尺寸。

如果此标志设为 false，[InputDecorator] 组件在布局时会忽略不可见的 [hint] 和 [hintText]。

默认值为 true。

### maintainLabelSize

即使 [label] 或 [labelText] 不可见，输入字段的尺寸是否应始终大于或等于 [label] 或 [labelText] 的尺寸。

如果此标志设为 false，[InputDecorator] 组件在布局时会忽略 [label] 和 [labelText]。

出于兼容性原因，默认值为 false。

### prefix

可选组件，放置在输入内容之前的一行。

例如，此属性可用于为文字添加一些内边距（否则需要通过 [prefixText] 指定），或在输入内容前添加自定义组件。该组件的基线会与输入内容的基线对齐。

[prefix] 和 [prefixText] 只能指定其中一个。

如果同时指定了 [prefixIcon]，[prefix] 会出现在其后面。

另请参阅：

- [suffix]，与之等效，但位于尾部边缘。

### prefixIcon

出现在装饰容器内、[prefix] 或 [prefixText] 之前、文本字段可编辑部分之前的图标。

前缀图标的大小和颜色会使用 [IconTheme] 自动配置，因此无需在图标组件中显式指定。

前缀图标的约束最小尺寸为 48px × 48px，但可以扩展超出该尺寸。任何超过 24px 的图标都需要额外的内边距，以确保符合 Material Design 规范中输入框左边缘与前缀图标前导边缘之间 12px 内边距的要求。以下代码片段展示了如何为前缀图标的前导边缘添加内边距：

```dart
prefixIcon: Padding(
  padding: const EdgeInsetsDirectional.only(start: 12.0),
  child: _myIcon, // _myIcon is a 48px-wide widget.
)
```

{@macro material_ui.input_decorator.container_description}

可以使用具有固定 `widthFactor` 和 `heightFactor` 的 [Align] 来改变前缀图标的对齐方式。

<callout-box>

此示例展示了如何使用具有固定 `widthFactor` 和 `heightFactor` 的 [Align] 来改变前缀图标的对齐方式。

{@macro material_ui.dartpad_guide}

{@example /example/lib/input_decorator/input_decoration.prefix_icon.0.dart#body}

</callout-box>

另请参阅：

- [Icon] 和 [ImageIcon]，通常用于显示图标。
- [prefix] 和 [prefixText]，用于在文本字段前（但在图标之后）显示内容的其他方式。
- [suffixIcon]，与之相同，但位于尾部边缘。
- [Align]，一个在其自身范围内对齐子组件、并可选择根据子组件大小调整自身大小的组件。

### prefixIconColor

prefixIcon 的可选颜色。

默认值为 [iconColor]。

如果 [prefixIconColor] 是 [WidgetStateColor]，则实际生效的颜色可能取决于 [WidgetState.focused] 状态，即 [TextField] 是否获得了焦点。

### prefixIconConstraints

前缀图标的约束。

此属性可用于修改包裹 [prefixIcon] 的 [BoxConstraints]。

当需要将装饰的高度设置得比最小可点击高度（在视觉密度为 [VisualDensity.standard] 时为 48px）更小时，此属性尤其有用。可以通过将 [isDense] 设为 true，并将约束的最小高度和宽度设为小于最小可点击尺寸的值来实现。

<callout-box>

此示例展示了当 [prefixIconConstraints] 设为默认值和未设置默认值时，两个 `TextField` 组件之间的差异。

必须将 [isDense] 属性设为 true，才能将约束设置为小于 48px。

如果为 null，则使用最小宽度和高度均为 48px 的 [BoxConstraints]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/input_decorator/input_decoration.prefix_icon_constraints.0.dart#body}

</callout-box>

### prefixStyle

用于 [prefixText] 的样式。

如果 [prefixStyle] 是 [WidgetStateTextStyle]，则实际生效的文字样式可能取决于 [WidgetState.focused] 状态，即 [TextField] 是否获得了焦点。

如果为 null，则默认使用 [hintStyle]。

另请参阅：

- [suffixStyle]，与之等效，但位于尾部边缘。

### prefixText

可选的前缀文字，放置在输入内容之前的一行。

使用 [prefixStyle]。如果未指定 [prefixStyle]，则使用 [hintStyle]。前缀文字不会作为用户输入内容的一部分被返回。

如果需要更复杂的前缀，请考虑改用 [prefix]。[prefix] 和 [prefixText] 只能指定其中一个。

如果同时指定了 [prefixIcon]，[prefixText] 会出现在其后面。

另请参阅：

- [suffixText]，与之等效，但位于尾部边缘。

### semanticCounterText

[counterText] 的语义标签。

默认值为 null。

如果提供，此值会替换 [counterText] 的语义标签。

### suffix

可选组件，放置在输入内容之后的一行。

例如，此属性可用于为文字添加一些内边距（否则需要通过 [suffixText] 指定），或在输入内容后添加自定义组件。该组件的基线会与输入内容的基线对齐。

[suffix] 和 [suffixText] 只能指定其中一个。

如果同时指定了 [suffixIcon]，[suffix] 会出现在其前面。

另请参阅：

- [prefix]，与之等效，但位于前导边缘。

### suffixIcon

出现在装饰容器内、文本字段可编辑部分之后、[suffix] 或 [suffixText] 之后的图标。

后缀图标的大小和颜色会使用 [IconTheme] 自动配置，因此无需在图标组件中显式指定。

后缀图标的约束最小尺寸为 48px × 48px，但可以扩展超出该尺寸。任何超过 24px 的图标都需要额外的内边距，以确保符合 Material Design 规范中输入框右边缘与前缀图标尾部边缘之间 12px 内边距的要求。以下代码片段展示了如何为后缀图标的尾部边缘添加内边距：

```dart
suffixIcon: Padding(
  padding: const EdgeInsetsDirectional.only(end: 12.0),
  child: _myIcon, // myIcon is a 48px-wide widget.
)
```

装饰容器是指当 [filled] 为 true 时被填充、并按 [border] 绘制边框的区域。该区域与 [icon] 相邻，且位于包含 [helperText]、[errorText] 和 [counterText] 的组件上方。

可以使用具有固定 `widthFactor` 和 `heightFactor` 的 [Align] 来改变后缀图标的对齐方式。

<callout-box>

此示例展示了如何使用具有固定 `widthFactor` 和 `heightFactor` 的 [Align] 来改变后缀图标的对齐方式。

{@macro material_ui.dartpad_guide}

{@example /example/lib/input_decorator/input_decoration.suffix_icon.0.dart#body}

</callout-box>

另请参阅：

- [Icon] 和 [ImageIcon]，通常用于显示图标。
- [suffix] 和 [suffixText]，用于在文本字段后（但在图标之前）显示内容的其他方式。
- [prefixIcon]，与之相同，但位于前导边缘。
- [Align]，一个在其自身范围内对齐子组件、并可选择根据子组件大小调整自身大小的组件。

### suffixIconColor

[suffixIcon] 的可选颜色。

默认值为 [iconColor]。

如果 [suffixIconColor] 是 [WidgetStateColor]，则实际生效的颜色可能取决于 [WidgetState.focused] 状态，即 [TextField] 是否获得了焦点。

### suffixIconConstraints

后缀图标的约束。

此属性可用于修改包裹 [suffixIcon] 的 [BoxConstraints]。

当需要将装饰的高度设置得比最小可点击高度（在视觉密度为 [VisualDensity.standard] 时为 48px）更小时，此属性尤其有用。可以通过将 [isDense] 设为 true，并将约束的最小高度和宽度设为小于最小可点击尺寸的值来实现。

如果为 null，则使用最小宽度和高度均为 48px 的 [BoxConstraints]。

<callout-box>

此示例展示了当 [suffixIconConstraints] 设为默认值和未设置默认值时，两个 `TextField` 组件之间的差异。

必须将 [isDense] 属性设为 true，才能将约束设置为小于 48px。

如果为 null，则使用最小宽度和高度均为 48px 的 [BoxConstraints]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/input_decorator/input_decoration.suffix_icon_constraints.0.dart#body}

</callout-box>

### suffixStyle

用于 [suffixText] 的样式。

如果 [suffixStyle] 是 [WidgetStateTextStyle]，则实际生效的文字样式可能取决于 [WidgetState.focused] 状态，即 [TextField] 是否获得了焦点。

如果为 null，则默认使用 [hintStyle]。

另请参阅：

- [prefixStyle]，与之等效，但位于前导边缘。

### suffixText

可选的后缀文字，放置在输入内容之后的一行。

使用 [suffixStyle]。如果未指定 [suffixStyle]，则使用 [hintStyle]。后缀文字不会作为用户输入内容的一部分被返回。

如果需要更复杂的后缀，请考虑改用 [suffix]。[suffix] 和 [suffixText] 只能指定其中一个。

如果同时指定了 [suffixIcon]，[suffixText] 会出现在其前面。

另请参阅：

- [prefixText]，与之等效，但位于前导边缘。

### visualDensity

定义装饰布局的紧凑程度。

默认或用户指定的 [contentPadding] 的垂直部分会根据 [visualDensity] 自动调整。

当视觉密度为 [VisualDensity.compact] 时，[contentPadding] 的垂直部分会减少 8 像素。

当视觉密度为 [VisualDensity.comfortable] 时，[contentPadding] 的垂直部分会减少 4 像素。

当视觉密度为 [VisualDensity.standard] 时，[contentPadding] 的垂直部分不会改变。

如果为 null，则使用环境 [InputDecorationThemeData.visualDensity]。如果该值也为 null，则使用 [ThemeData.visualDensity]。

另请参阅：

- [ThemeData.visualDensity]，用于为 [Theme] 内的所有组件指定 [visualDensity]。
- [InputDecorationThemeData.visualDensity]，可为给定的装饰器覆盖此设置。

## 实例方法

### applyDefaults

```dart
InputDecoration applyDefaults(Object inputDecorationTheme)
```

供 [TextField] 和 [InputDecorator] 等组件使用，用于创建一个新的 [InputDecoration]，其默认值取自 [inputDecorationTheme]。

此 [InputDecoration] 中只有值为 null 的属性会被 [inputDecorationTheme] 中对应的值替换。

### copyWith

```dart
InputDecoration copyWith({
  Widget? icon,
  Color? iconColor,
  Widget? label,
  String? labelText,
  TextStyle? labelStyle,
  TextStyle? floatingLabelStyle,
  Widget? helper,
  String? helperText,
  TextStyle? helperStyle,
  int? helperMaxLines,
  String? hintText,
  Widget? hint,
  TextStyle? hintStyle,
  TextDirection? hintTextDirection,
  Duration? hintFadeDuration,
  int? hintMaxLines,
  bool? maintainHintHeight,
  bool? maintainHintSize,
  bool? maintainLabelSize,
  Widget? error,
  String? errorText,
  TextStyle? errorStyle,
  int? errorMaxLines,
  FloatingLabelBehavior? floatingLabelBehavior,
  FloatingLabelAlignment? floatingLabelAlignment,
  bool? isCollapsed,
  bool? isDense,
  EdgeInsetsGeometry? contentPadding,
  Widget? prefixIcon,
  Widget? prefix,
  String? prefixText,
  BoxConstraints? prefixIconConstraints,
  TextStyle? prefixStyle,
  Color? prefixIconColor,
  Widget? suffixIcon,
  Widget? suffix,
  String? suffixText,
  TextStyle? suffixStyle,
  Color? suffixIconColor,
  BoxConstraints? suffixIconConstraints,
  Widget? counter,
  String? counterText,
  TextStyle? counterStyle,
  bool? filled,
  Color? fillColor,
  Color? focusColor,
  Color? hoverColor,
  InputBorder? errorBorder,
  InputBorder? focusedBorder,
  InputBorder? focusedErrorBorder,
  InputBorder? disabledBorder,
  InputBorder? enabledBorder,
  InputBorder? border,
  bool? enabled,
  String? semanticCounterText,
  bool? alignLabelWithHint,
  BoxConstraints? constraints,
  VisualDensity? visualDensity,
  SemanticsService? semanticsService,
})
```

创建此输入装饰的副本，并将给定字段替换为新值。
