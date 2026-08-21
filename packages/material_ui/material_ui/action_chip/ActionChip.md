---
title: ActionChip
slug: ActionChip-class
---

一个 Material Design 风格的操作纸片（action chip）。

操作纸片是一组选项,用于触发与主要内容相关的操作。操作纸片应在界面中动态地、根据上下文出现。

点击操作纸片可以触发一个操作,或显示进度与确认信息。在 Material 3 中,操作纸片支持禁用状态,将 [onPressed] 设为 null 即可指定该状态。对于早期版本的 Material Design,建议直接从界面中移除操作纸片,而不是显示一个禁用状态的纸片。

操作纸片通常显示在主要内容之后,例如卡片下方,或持续显示在屏幕底部。

Material 按钮组件 [ElevatedButton]、[TextButton] 和 [OutlinedButton] 是操作纸片的替代方案,它们应在界面中静态地、一致地出现。

要求其祖先节点之一必须是 [Material] 组件。

<callout-box>

此示例展示了如何创建一个带前置图标的 [ActionChip]。按下 [ActionChip] 时,图标会随之更新。

{@macro material_ui.dartpad_guide}

{@example /example/lib/action_chip/action_chip.0.dart#body}

</callout-box>

## Material Design 3

[ActionChip] 既可用作 Material Design 3 中的辅助纸片(Assist chip),也可用作建议纸片(Suggestion chip)。如果 [ThemeData.useMaterial3] 为 true,[ActionChip] 的样式将匹配 Material Design 3 的辅助纸片和建议纸片。

### 创建辅助纸片

辅助纸片用于提供一种快捷执行操作的方式。要创建操作纸片,将 icon 属性设置为代表该操作的图标,并将 label 设置为该操作的名称。

### 创建建议纸片

建议纸片通常用于向用户展示生成的建议,例如对某条消息的建议回复。

要创建建议纸片,将 label 设置为该建议内容,且不设置 icon 属性。

另请参阅:

- [Chip],一种用于显示信息且可被删除的纸片。
- [InputChip],一种以紧凑形式表示复杂信息的纸片,例如一个实体(人物、地点或事物)或对话文本。
- [ChoiceChip],允许从一组选项中进行单选。选择纸片包含相关的描述性文本或分类信息。
- [CircleAvatar],用于显示人物的图像或首字母。
- [Wrap],一个以多行水平或垂直方式排列其子组件的组件。
- <https://material.io/design/components/chips.html>

## 构造函数

### new

```dart
const ActionChip({
  super.key,
  Widget? avatar,
  required Widget label,
  TextStyle? labelStyle,
  EdgeInsetsGeometry? labelPadding,
  VoidCallback? onPressed,
  double? pressElevation,
  String? tooltip,
  BorderSide? side,
  OutlinedBorder? shape,
  Clip clipBehavior = Clip.none,
  FocusNode? focusNode,
  bool autofocus = false,
  WidgetStateProperty<Color?>? color,
  Color? backgroundColor,
  Color? disabledColor,
  EdgeInsetsGeometry? padding,
  VisualDensity? visualDensity,
  MaterialTapTargetSize? materialTapTargetSize,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  IconThemeData? iconTheme,
  BoxConstraints? avatarBoxConstraints,
  ChipAnimationStyle? chipAnimationStyle,
  MouseCursor? mouseCursor,
})
```

创建一个行为类似按钮的纸片。

[label]、[autofocus] 和 [clipBehavior] 参数不能为 null。当 [onPressed] 为 null 时,[ActionChip] 将处于禁用状态。[pressElevation] 和 [elevation] 必须为 null 或非负数。通常情况下,[pressElevation] 大于 [elevation]。

### elevated

```dart
const ActionChip.elevated({
  super.key,
  Widget? avatar,
  required Widget label,
  TextStyle? labelStyle,
  EdgeInsetsGeometry? labelPadding,
  VoidCallback? onPressed,
  double? pressElevation,
  String? tooltip,
  BorderSide? side,
  OutlinedBorder? shape,
  Clip clipBehavior = Clip.none,
  FocusNode? focusNode,
  bool autofocus = false,
  WidgetStateProperty<Color?>? color,
  Color? backgroundColor,
  Color? disabledColor,
  EdgeInsetsGeometry? padding,
  VisualDensity? visualDensity,
  MaterialTapTargetSize? materialTapTargetSize,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  IconThemeData? iconTheme,
  BoxConstraints? avatarBoxConstraints,
  ChipAnimationStyle? chipAnimationStyle,
  MouseCursor? mouseCursor,
})
```

创建一个带阴影效果、行为类似按钮的纸片。

[label]、[autofocus] 和 [clipBehavior] 参数不能为 null。当 [onPressed] 为 null 时,[ActionChip] 将处于禁用状态。[pressElevation] 和 [elevation] 必须为 null 或非负数。通常情况下,[pressElevation] 大于 [elevation]。
