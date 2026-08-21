---
title: DropdownButtonFormField
slug: DropdownButtonFormField-class
---

一个包含 [DropdownButton] 的 [FormField]。

这是一个便捷组件，将 [DropdownButton] 组件包装在 [FormField] 中。

不要求存在 [Form] 祖先。[Form] 允许一次性保存、重置或验证多个字段。如果不搭配 [Form] 使用，可以向构造函数传入一个 [GlobalKey]，并使用 [GlobalKey.currentState] 保存或重置表单字段。

`value` 参数对应 [FormField.initialValue]。

另请参阅：

- [DropdownButton]，不带 [Form] 集成的底层文本字段。

## 构造函数

### new

```dart
DropdownButtonFormField({
  super.key,
  required List<DropdownMenuItem<T>>? items,
  DropdownButtonBuilder? selectedItemBuilder,
  @Deprecated(
    'Use initialValue instead. '
    'This will set the initial value for the form field. '
    'This feature was deprecated after v3.33.0-1.0.pre.',
  )
  T? value,
  T? initialValue,
  Widget? hint,
  Widget? disabledHint,
  required ValueChanged<T?>? onChanged,
  VoidCallback? onTap,
  int elevation = 8,
  TextStyle? style,
  Widget? icon,
  Color? iconDisabledColor,
  Color? iconEnabledColor,
  double iconSize = 24.0,
  bool isDense = true,
  bool isExpanded = false,
  double? itemHeight,
  Color? focusColor,
  FocusNode? focusNode,
  bool autofocus = false,
  Color? dropdownColor,
  InputDecoration? decoration,
  super.onSaved,
  super.validator,
  super.errorBuilder,
  super.forceErrorText,
  AutovalidateMode? autovalidateMode,
  double? menuMaxHeight,
  bool? enableFeedback,
  AlignmentGeometry alignment = AlignmentDirectional.centerStart,
  BorderRadius? borderRadius,
  EdgeInsetsGeometry? padding,
  bool barrierDismissible = true,
  MouseCursor? mouseCursor,
  MouseCursor? dropdownMenuItemMouseCursor,
})
```

创建一个 [DropdownButton] 组件，它是一个包装在 [InputDecorator] 中的 [FormField]。

有关 `onSaved`、`validator` 或 `autovalidateMode` 参数的说明，参见 [FormField]。其余参数（[decoration] 除外）参见 [DropdownButton]。

## 实例属性

### barrierDismissible

决定点击下拉框外部是否会关闭它。

默认值为 `true`。

### decoration

围绕下拉按钮表单字段显示的装饰。

默认情况下，会在下拉按钮字段下方绘制一条水平线，但也可配置为显示图标、标签、提示文本和错误文本。

如果未指定，将使用一个 [InputDecorator]，其 `focusColor` 会被设置为传入的 `focusColor`（如果有的话）。

### dropdownMenuItemMouseCursor

鼠标指针进入或悬停在此按钮的 [DropdownMenuItem] 上时使用的光标。

{@macro material_ui.InkWell.mouseCursor}

如果此属性为 null，将使用 [WidgetStateMouseCursor.adaptiveClickable]。

### mouseCursor

鼠标指针进入或悬停在下拉按钮及其 [DropdownMenuItem] 上时使用的光标。

{@macro material_ui.InkWell.mouseCursor}

如果此属性为 null，将使用 [WidgetStateMouseCursor.adaptiveClickable]。

### onChanged

{@macro material_ui.dropdownButton.onChanged}

此回调在父级 [Form] 的 [Form.onChanged] 回调之后被调用。字段更新后的值可在 [Form.onChanged] 回调中通过 [FormFieldState.value] 获取。
