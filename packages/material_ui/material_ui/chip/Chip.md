---
title: Chip
slug: Chip-class
---

一个 Material Design 纸片（chip）。

纸片是紧凑的元素，用于表示属性、文本、实体或操作。

提供非空的 [onDeleted] 回调会使该纸片包含一个用于删除自身的按钮。

其祖先组件必须包含 [Material]、[MediaQuery]、[Directionality] 和 [MaterialLocalizations]。通常这些组件都由 [MaterialApp] 和 [Scaffold] 提供。[label] 和 [clipBehavior] 参数不能为空。

<callout-box>

```dart
Chip(
  avatar: CircleAvatar(
    backgroundColor: Colors.grey.shade800,
    child: const Text('AB'),
  ),
  label: const Text('Aaron Burr'),
)
```

</callout-box>

另请参阅：

- [InputChip]，一种以紧凑形式表示复杂信息的纸片，例如实体（人物、地点或事物）或会话文本。
- [ChoiceChip]，允许从一组选项中进行单选。选择型纸片包含相关的描述文字或分类。
- [FilterChip]，使用标签或描述性词语来过滤内容。
- [ActionChip]，表示与主要内容相关的操作。
- [CircleAvatar]，用于显示实体的图像或首字母缩写。
- [Wrap]，一个以多行水平或垂直方式排列子组件的组件。
- <https://material.io/design/components/chips.html>

## 构造函数

### new

```dart
const Chip({
  super.key,
  Widget? avatar,
  required Widget label,
  TextStyle? labelStyle,
  EdgeInsetsGeometry? labelPadding,
  Widget? deleteIcon,
  VoidCallback? onDeleted,
  Color? deleteIconColor,
  String? deleteButtonTooltipMessage,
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
  BoxConstraints? avatarBoxConstraints,
  BoxConstraints? deleteIconBoxConstraints,
  ChipAnimationStyle? chipAnimationStyle,
  MouseCursor? mouseCursor,
})
```

创建一个 Material Design 纸片。

[elevation] 必须为空或非负数。
