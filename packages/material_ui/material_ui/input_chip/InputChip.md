---
title: InputChip
slug: InputChip-class
---

一个 Material Design 风格的输入纸片（input chip）。

输入纸片以紧凑的形式表示一条复杂的信息，例如某个实体（人、地点或事物）或会话文本。

通过设置 [onSelected] 可以让输入纸片变为可选中，通过设置 [onDeleted] 可以让其变为可删除，还可以通过 [onPressed] 让其像按钮一样可被按下。输入纸片有一个 [label]，还可以拥有前置图标（参见 [avatar]）和后置图标（[deleteIcon]）。颜色和内边距均可自定义。

其祖先组件中必须有一个是 [Material] 组件。

输入纸片可以与其他 UI 元素配合使用，可以出现在：

- 一个 [Wrap] 组件中。
- 一个可水平滚动的列表中，例如配置了 [ListView.scrollDirection] 为 [Axis.horizontal] 的 [ListView]。

<callout-box>

此示例演示了如何创建带有 [onSelected] 和 [onDeleted] 回调的 [InputChip]。当用户点击该纸片时，纸片会被选中；当用户点击删除图标时，纸片会被删除。

{@macro material_ui.dartpad_guide}

{@example /example/lib/input_chip/input_chip.0.dart#body}

</callout-box>

<callout-box>

以下示例演示了如何根据用户的文本输入生成 [InputChip]。当用户在文本框中输入一种披萨配料时，会向用户展示一个建议列表；选择其中一项建议后，文本框中会生成一个 [InputChip]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/input_chip/input_chip.1.dart#body}

</callout-box>

## Material Design 3

[InputChip] 可用于实现 Material Design 3 中的输入纸片。如果 [ThemeData.useMaterial3] 为 true，[InputChip] 的样式将匹配 Material Design 3 中输入纸片的规范。

另请参阅：

- [Chip]，一种可显示信息且可删除的纸片。
- [ChoiceChip]，允许从一组选项中进行单选。选择纸片包含相关的描述文本或类别。
- [FilterChip]，使用标签或描述性词语来过滤内容。
- [ActionChip]，表示与主要内容相关的一个操作。
- [CircleAvatar]，显示人物的图片或姓名首字母。
- [Wrap]，一个以多行水平或多列垂直方式排列其子组件的组件。
- <https://material.io/design/components/chips.html>

## 构造函数

### new

```dart
const InputChip({
  super.key,
  Widget? avatar,
  required Widget label,
  TextStyle? labelStyle,
  EdgeInsetsGeometry? labelPadding,
  bool selected = false,
  bool isEnabled = true,
  ValueChanged<bool>? onSelected,
  Widget? deleteIcon,
  VoidCallback? onDeleted,
  Color? deleteIconColor,
  String? deleteButtonTooltipMessage,
  VoidCallback? onPressed,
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

创建一个 [InputChip]。

不能同时指定 [onPressed] 和 [onSelected] 回调。当 [onPressed] 和 [onSelected] 均为 null 时，该纸片将被禁用。

[pressElevation] 和 [elevation] 必须为 null 或非负数。通常 [pressElevation] 大于 [elevation]。
