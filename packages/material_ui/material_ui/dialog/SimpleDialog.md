---
title: SimpleDialog
slug: SimpleDialog-class
---

一个简单的 Material Design 对话框。

简单对话框为用户提供多个选项之间的选择。简单对话框有一个可选的标题，显示在选项上方。

选项通常用 [SimpleDialogOption] 组件表示。如果使用其他组件，请参阅 [contentPadding] 以了解获得 Material Design 期望间距的相关约定说明。

对于用于告知用户某种情况的对话框，考虑使用 [AlertDialog]。

通常作为子组件传给 [showDialog]，由后者负责显示该对话框。

{@animation 350 622 https://flutter.github.io/assets-for-api-docs/assets/material/simple_dialog.mp4}

<callout-box>

在此示例中，要求用户在两个选项之间进行选择。这些选项用一个枚举表示。此处的 [showDialog] 方法返回一个 [Future]，其结果值为该枚举的一个取值。如果用户取消对话框（例如在 Android 上按返回键，或点击对话框背后的遮罩），则该 future 会以 null 值结束。

此示例中的返回值被用作 switch 语句的索引。将枚举作为返回值、再用它驱动 switch 语句的一个好处是：如果 switch 语句没有覆盖枚举的每一个取值，分析器会予以标记。

```dart
Future<void> _askedToLead() async {
  switch (await showDialog<Department>(
    context: context,
    builder: (BuildContext context) {
      return SimpleDialog(
        title: const Text('Select assignment'),
        children: <Widget>[
          SimpleDialogOption(
            onPressed: () { Navigator.pop(context, Department.treasury); },
            child: const Text('Treasury department'),
          ),
          SimpleDialogOption(
            onPressed: () { Navigator.pop(context, Department.state); },
            child: const Text('State department'),
          ),
        ],
      );
    }
  )) {
    case Department.treasury:
      // Let's go.
      // ...
    break;
    case Department.state:
      // ...
    break;
    case null:
      // dialog dismissed
    break;
  }
}
```

</callout-box>

另请参阅：

- [SimpleDialogOption]，此类对话框中使用的选项。
- [AlertDialog]，用于主体下方带有一排按钮的对话框。
- [Dialog]，[SimpleDialog] 和 [AlertDialog] 均基于此类。
- [showDialog]，用于实际显示对话框并返回其结果。
- <https://material.io/design/components/dialogs.html#simple-dialog>

## 构造函数

### new

```dart
const SimpleDialog({
  super.key,
  Widget? title,
  EdgeInsetsGeometry titlePadding = const EdgeInsets.fromLTRB(
    24.0,
    24.0,
    24.0,
    0.0,
  ),
  TextStyle? titleTextStyle,
  List<Widget>? children,
  EdgeInsetsGeometry contentPadding = const EdgeInsets.fromLTRB(
    0.0,
    12.0,
    0.0,
    16.0,
  ),
  TextStyle? contentTextStyle,
  Color? backgroundColor,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  String? semanticLabel,
  EdgeInsets? insetPadding,
  Clip? clipBehavior,
  ShapeBorder? shape,
  AlignmentGeometry? alignment,
  BoxConstraints? constraints,
})
```

创建一个简单对话框。

通常与 [showDialog] 搭配使用。

## 实例属性

### alignment

{@macro material_ui.dialog.shape}

### backgroundColor

{@macro material_ui.dialog.backgroundColor}

### children

对话框的（可选）内容，显示在标题下方的 [SingleChildScrollView] 中。

通常是一个 [SimpleDialogOption] 列表。

### clipBehavior

{@macro material_ui.dialog.clipBehavior}

### constraints

{@macro material_ui.dialog.constraints}

### contentPadding

内容周围的内边距。

默认情况下，顶部为 12 像素，底部为 16 像素。这是为了配合子组件使用的左右 24 像素、上下 8 像素内边距，从而使内容相对标题缩进 20 像素，相对底部缩进 24 像素，相对两侧缩进 24 像素。

[SimpleDialogOption] 组件即使用这样的内边距。

如果没有 [title]，应调整 [contentPadding]，使顶部内边距最终为 24 像素。

### contentTextStyle

此 [SimpleDialog] 中 [children] 内文本的样式。

如果为 null，则使用 [DialogThemeData.contentTextStyle]。如果该值也为 null，Material 2 下默认使用 [TextTheme.titleMedium]，Material 3 下默认使用 [TextTheme.bodyMedium]。

### elevation

{@macro material_ui.dialog.elevation}

### insetPadding

{@macro material_ui.dialog.insetPadding}

### semanticLabel

对话框的语义标签，供无障碍框架在对话框打开和关闭时用于播报屏幕切换。

如果未提供此标签，则会在 [title] 非空时从中推断出一个语义标签。如果没有标题，标签将取自 [MaterialLocalizations.dialogLabel]。

另请参阅：

- [SemanticsConfiguration.namesRoute]，描述此值的使用方式。

### shadowColor

{@macro material_ui.dialog.shadowColor}

### shape

{@macro material_ui.dialog.shape}

### surfaceTintColor

{@macro material_ui.dialog.surfaceTintColor}

### title

对话框的（可选）标题，以大号字体显示在对话框顶部。

通常是一个 [Text] 组件。

### titlePadding

标题周围的内边距。

如果没有标题，则不提供内边距。

默认情况下，此属性在标题的左侧、顶部和右侧提供 Material Design 推荐的 24 像素内边距。

有关 [title] 与 [children] 之间内边距的约定，参见 [contentPadding]。

### titleTextStyle

此 [SimpleDialog] 中 [title] 内文本的样式。

如果为 null，则使用 [DialogThemeData.titleTextStyle]。如果该值为 null，默认使用 [ThemeData.textTheme] 的 [TextTheme.titleLarge]。
