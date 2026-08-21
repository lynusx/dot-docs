---
title: SimpleDialogOption
slug: SimpleDialogOption-class
---

在 [SimpleDialog] 中使用的一个选项。

简单对话框为用户提供多个选项之间的选择。此组件通常用于表示每一个选项。当用户选择此选项时，组件会调用 [onPressed] 回调，该回调通常使用 [Navigator.pop] 关闭对话框。

[SimpleDialogOption] 的内边距经过配置，可与默认的 [SimpleDialog.contentPadding] 组合，使各选项在垂直方向上相距 8 像素，对话框标题与第一个选项之间相距 20 像素，最后一个选项与对话框底部之间相距 24 像素。

<callout-box>

```dart
SimpleDialogOption(
  onPressed: () { Navigator.pop(context, Department.treasury); },
  child: const Text('Treasury department'),
)
```

</callout-box>

另请参阅：

- [SimpleDialog]，使用此组件的对话框。
- [showDialog]，用于实际显示对话框并返回其结果。
- [TextButton]，常用作其他类型对话框（如 [AlertDialog]）中的操作按钮。
- <https://material.io/design/components/dialogs.html#simple-dialog>

## 构造函数

### new

```dart
const SimpleDialogOption({
  super.key,
  VoidCallback? onPressed,
  EdgeInsets? padding,
  Widget? child,
})
```

为 [SimpleDialog] 创建一个选项。

## 实例属性

### child

此组件在组件树中下方的子组件。

通常是一个 [Text] 组件。

### onPressed

选中此选项时调用的回调。

如果此值设为 null，则该选项无法被选择。

在 [SimpleDialog] 中使用时，通常会调用 [Navigator.pop] 并传入一个值，供 [showDialog] 用于完成其 future。

### padding

围绕 [child] 的间距量。

默认值为 `EdgeInsets.symmetric(vertical: 8.0, horizontal: 24.0)`。
