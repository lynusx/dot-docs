---
title: RawChip
slug: RawChip-class
---

一个原始的 Material Design 纸片。

它是所有纸片组件类型的聚合基础。通常不会直接创建它，而是使用适合具体场景的其他纸片类型：

- [Chip] 是一种只能显示信息并可以删除的简单纸片。
- [InputChip] 以紧凑形式表示复杂信息，例如实体（人物、地点或事物）或会话文本。
- [ChoiceChip] 允许从一组选项中进行单选。
- [FilterChip] 是一种使用标签或描述性词语来过滤内容的纸片。
- [ActionChip] 显示一组与主要内容相关的操作。

通常只有在需要创建自定义纸片类型时才会使用原始纸片。

原始纸片可以通过设置 [onSelected] 来选中，通过设置 [onDeleted] 来删除，也可以通过 [onPressed] 像按钮一样被按下。它们有一个 [label]，还可以有一个前置图标（参见 [avatar]）和一个后置图标（[deleteIcon]）。颜色和内边距均可自定义。

要求其祖先组件之一为 [Material] 组件。

另请参阅：

- [CircleAvatar]，用于显示人物的图像或姓名缩写。
- [Wrap]，一个以多行水平或垂直方式排列子组件的组件。
- <https://material.io/design/components/chips.html>

## 构造函数

### new

```dart
const RawChip({
  super.key,
  ChipThemeData? defaultProperties,
  Widget? avatar,
  required Widget label,
  TextStyle? labelStyle,
  EdgeInsetsGeometry? padding,
  VisualDensity? visualDensity,
  EdgeInsetsGeometry? labelPadding,
  Widget? deleteIcon,
  VoidCallback? onDeleted,
  Color? deleteIconColor,
  String? deleteButtonTooltipMessage,
  VoidCallback? onPressed,
  ValueChanged<bool>? onSelected,
  double? pressElevation,
  bool tapEnabled = true,
  bool selected = false,
  bool isEnabled = true,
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

创建一个 RawChip。

不能同时指定 [onPressed] 和 [onSelected] 回调。

[pressElevation] 和 [elevation] 必须为空或非负数。通常 [pressElevation] 大于 [elevation]。

## 实例属性

### defaultProperties

在其他地方未指定纸片属性时，定义这些属性的默认值。

如果为空，将使用 [ChipThemeData.fromDefaults] 作为默认属性。

### tapEnabled

如果设置了此项，表示当所有点击回调（[onSelected]、[onPressed]）都为空时，纸片应处于禁用状态。

例如，[Chip] 类将此设置为 false，因为它仅用于显示信息，即使未设置任何回调，也不能被禁用。

默认为 true。
