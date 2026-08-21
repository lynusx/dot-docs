---
title: FilterChip
slug: FilterChip-class
---

一个 Material Design 筛选纸片（filter chip）。

筛选纸片使用标签或描述性词语来筛选内容。

筛选纸片是 [Checkbox] 或 [Switch] 组件的良好替代方案。与这些替代方案不同，筛选纸片可以在紧凑的区域内清晰划分并呈现各个选项。

要求其祖先之一必须是 [Material] 组件。

<callout-box>

此示例展示了如何使用 [FilterChip] 筛选训练项目。

{@macro material_ui.dartpad_guide}

{@example /example/lib/filter_chip/filter_chip.0.dart#body}

</callout-box>

## Material Design 3

[FilterChip] 可用作 Material Design 3 中的多选筛选纸片（Filter chip）。如果 [ThemeData.useMaterial3] 为 true，则 [FilterChip] 的样式会匹配 Material Design 3 对筛选纸片的规范。单选筛选纸片请使用 [ChoiceChip]。

另请参阅：

- [Chip]，一种显示信息且可删除的纸片。
- [InputChip]，一种以紧凑形式表示复杂信息（例如实体——人物、地点或事物，或对话文本）的纸片。
- [ChoiceChip]，允许从一组选项中进行单一选择。选择纸片包含相关的描述性文字或分类。
- [ActionChip]，表示与主要内容相关的一个操作。
- [CircleAvatar]，用于显示人物的图片或姓名首字母。
- [Wrap]，一个以多行水平或垂直排列方式显示子组件的组件。
- <https://material.io/design/components/chips.html>

## 构造函数

### new

```dart
const FilterChip({
  super.key,
  Widget? avatar,
  required Widget label,
  TextStyle? labelStyle,
  EdgeInsetsGeometry? labelPadding,
  bool selected = false,
  required ValueChanged<bool>? onSelected,
  Widget? deleteIcon,
  VoidCallback? onDeleted,
  Color? deleteIconColor,
  String? deleteButtonTooltipMessage,
  double? pressElevation,
  Color? disabledColor,
  Color? selectedColor,
  String? tooltip,
  BorderSide? side,
  OutlinedBorder? shape,
  Clip clipBehavior = Clip.none,
  FocusNode? focusNode,
  bool autofocus = false,
  WidgetStateProperty<Color?>? color,
  Color? backgroundColor,
  EdgeInsetsGeometry? padding,
  VisualDensity? visualDensity,
  MaterialTapTargetSize? materialTapTargetSize,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  IconThemeData? iconTheme,
  Color? selectedShadowColor,
  bool? showCheckmark,
  Color? checkmarkColor,
  ShapeBorder avatarBorder = const CircleBorder(),
  BoxConstraints? avatarBoxConstraints,
  BoxConstraints? deleteIconBoxConstraints,
  ChipAnimationStyle? chipAnimationStyle,
  MouseCursor? mouseCursor,
})
```

创建一个行为类似复选框的纸片。

[selected]、[label]、[autofocus] 和 [clipBehavior] 参数不能为 null。当 [onSelected] 为 null 时，[FilterChip] 将被禁用。[pressElevation] 和 [elevation] 必须为 null 或非负数。通常 [pressElevation] 大于 [elevation]。

### elevated

```dart
const FilterChip.elevated({
  super.key,
  Widget? avatar,
  required Widget label,
  TextStyle? labelStyle,
  EdgeInsetsGeometry? labelPadding,
  bool selected = false,
  required ValueChanged<bool>? onSelected,
  Widget? deleteIcon,
  VoidCallback? onDeleted,
  Color? deleteIconColor,
  String? deleteButtonTooltipMessage,
  double? pressElevation,
  Color? disabledColor,
  Color? selectedColor,
  String? tooltip,
  BorderSide? side,
  OutlinedBorder? shape,
  Clip clipBehavior = Clip.none,
  FocusNode? focusNode,
  bool autofocus = false,
  WidgetStateProperty<Color?>? color,
  Color? backgroundColor,
  EdgeInsetsGeometry? padding,
  VisualDensity? visualDensity,
  MaterialTapTargetSize? materialTapTargetSize,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  IconThemeData? iconTheme,
  Color? selectedShadowColor,
  bool? showCheckmark,
  Color? checkmarkColor,
  ShapeBorder avatarBorder = const CircleBorder(),
  BoxConstraints? avatarBoxConstraints,
  BoxConstraints? deleteIconBoxConstraints,
  ChipAnimationStyle? chipAnimationStyle,
  MouseCursor? mouseCursor,
})
```

创建一个带有阴影高度、行为类似复选框的纸片。

[selected]、[label]、[autofocus] 和 [clipBehavior] 参数不能为 null。当 [onSelected] 为 null 时，[FilterChip] 将被禁用。[pressElevation] 和 [elevation] 必须为 null 或非负数。通常 [pressElevation] 大于 [elevation]。
