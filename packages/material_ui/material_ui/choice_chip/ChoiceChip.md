---
title: ChoiceChip
slug: ChoiceChip-class
---

一个 Material Design 选择纸片（choice chip）。

[ChoiceChip] 表示从一组选项中做出的单一选择。选择纸片包含相关的描述性文字或分类。

要求其祖先之一必须是 [Material] 组件。

<callout-box>

此示例展示了如何创建带有 [onSelected] 的 [ChoiceChip]。当用户点击时，该纸片会被选中。

{@macro material_ui.dartpad_guide}

{@example /example/lib/choice_chip/choice_chip.0.dart#body}

</callout-box>

## Material Design 3

[ChoiceChip] 可用作 Material Design 3 中的单选筛选纸片（Filter chip）。如果 [ThemeData.useMaterial3] 为 true，则 [ChoiceChip] 的样式会匹配 Material Design 3 对筛选纸片的规范。多选筛选纸片请使用 [FilterChip]。

另请参阅：

- [Chip]，一种显示信息且可删除的纸片。
- [InputChip]，一种以紧凑形式表示复杂信息（例如实体——人物、地点或事物，或对话文本）的纸片。
- [FilterChip]，使用标签或描述性词语来筛选内容。
- [ActionChip]，表示与主要内容相关的一个操作。
- [CircleAvatar]，用于显示人物的图片或姓名首字母。
- [Wrap]，一个以多行水平或垂直排列方式显示子组件的组件。
- <https://material.io/design/components/chips.html>

## 构造函数

### new

```dart
const ChoiceChip({
  super.key,
  Widget? avatar,
  required Widget label,
  TextStyle? labelStyle,
  EdgeInsetsGeometry? labelPadding,
  ValueChanged<bool>? onSelected,
  double? pressElevation,
  required bool selected,
  Color? selectedColor,
  Color? disabledColor,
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
  ChipAnimationStyle? chipAnimationStyle,
  MouseCursor? mouseCursor,
})
```

创建一个行为类似单选按钮的纸片。

[label]、[selected]、[autofocus] 和 [clipBehavior] 参数不能为 null。当 [onSelected] 为 null 时，[ChoiceChip] 将被禁用。[pressElevation] 和 [elevation] 必须为 null 或非负数。通常 [pressElevation] 大于 [elevation]。

### elevated

```dart
const ChoiceChip.elevated({
  super.key,
  Widget? avatar,
  required Widget label,
  TextStyle? labelStyle,
  EdgeInsetsGeometry? labelPadding,
  ValueChanged<bool>? onSelected,
  double? pressElevation,
  required bool selected,
  Color? selectedColor,
  Color? disabledColor,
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
  ChipAnimationStyle? chipAnimationStyle,
  MouseCursor? mouseCursor,
})
```

创建一个带有阴影高度、行为类似单选按钮的纸片。

[label]、[selected]、[autofocus] 和 [clipBehavior] 参数不能为 null。当 [onSelected] 为 null 时，[ChoiceChip] 将被禁用。[pressElevation] 和 [elevation] 必须为 null 或非负数。通常 [pressElevation] 大于 [elevation]。
