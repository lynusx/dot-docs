---
title: DropdownMenuFormField
slug: DropdownMenuFormField-class
---

一个包含 [DropdownMenu] 的 [FormField]。

这是一个便捷组件，将 [DropdownMenu] 组件包装在 [FormField] 中。

不需要 [Form] 祖先节点。[Form] 允许一次性保存、重置或校验多个字段。如果不使用 [Form]，可以向构造函数传入一个 [GlobalKey]，并使用 [GlobalKey.currentState] 来保存或重置该表单字段。

`value` 参数会映射到 [FormField.initialValue]。

另请参阅：

- [DropdownMenu]，即底层不带 [Form] 集成的文本字段。

## 构造函数

### new

```dart
DropdownMenuFormField({
  super.key,
  bool enabled = true,
  double? width,
  double? menuHeight,
  Widget? leadingIcon,
  Widget? trailingIcon,
  bool showTrailingIcon = true,
  FocusNode? trailingIconFocusNode,
  Widget? label,
  String? hintText,
  String? helperText,
  Widget? selectedTrailingIcon,
  bool enableFilter = false,
  bool enableSearch = true,
  TextInputType? keyboardType,
  TextStyle? textStyle,
  TextAlign textAlign = TextAlign.start,
  Object? inputDecorationTheme,
  DropdownMenuDecorationBuilder? decorationBuilder,
  MenuStyle? menuStyle,
  TextEditingController? controller,
  T? initialSelection,
  ValueChanged<T?>? onSelected,
  FocusNode? focusNode,
  bool? requestFocusOnTap,
  bool selectOnly = false,
  EdgeInsetsGeometry? expandedInsets,
  Offset? alignmentOffset,
  FilterCallback<T>? filterCallback,
  SearchCallback<T>? searchCallback,
  required List<DropdownMenuEntry<T>> dropdownMenuEntries,
  List<TextInputFormatter>? inputFormatters,
  DropdownMenuCloseBehavior closeBehavior = DropdownMenuCloseBehavior.all,
  int maxLines = 1,
  TextInputAction? textInputAction,
  double? cursorHeight,
  MenuController? menuController,
  super.restorationId,
  super.onSaved,
  AutovalidateMode autovalidateMode = AutovalidateMode.disabled,
  super.validator,
  super.forceErrorText,
  super.errorBuilder,
})
```

创建一个 [DropdownMenu] 组件，它同时也是一个 [FormField]。

有关 `onSaved`、`validator` 或 `autovalidateMode` 参数的说明，请参阅 [FormField]。其余参数请参阅 [DropdownMenu]。

## 实例属性

### controller

控制正在编辑的文本。

如果为 null，此组件会创建自己的 [TextEditingController]。

### dropdownMenuEntries

[DropdownMenuFormField] 中菜单项的描述信息。

这是一个必需参数。建议至少提供一个 [DropdownMenuEntry]。如果传入空列表，菜单将为空，仅保留内边距占用的空间。

### onSelected

当用户做出选择时调用此回调。

当用户选择某一项时，回调会接收到该选中项、类型为 `T` 的值。也可能以 `null` 调用此回调，表示选择已被清除或未选择任何项。

默认值为 null。如果此回调本身为 null，组件仍会用选中项的标签更新文本字段。
