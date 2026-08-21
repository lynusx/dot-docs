---
title: TimePickerDialog
slug: TimePickerDialog-class
---

一个设计用于在弹出对话框内显示的 Material Design 时间选择器。

将此组件传给 [showDialog]。如果用户点击"确定"按钮，[showDialog] 返回的值就是选中的 [TimeOfDay]；如果用户点击"取消"按钮，则返回 null。选中的时间通过调用 [Navigator.pop] 上报。

使用 [showTimePicker] 显示一个已经包含 [TimePickerDialog] 的对话框。

## 构造函数

### new

```dart
const TimePickerDialog({
  super.key,
  required TimeOfDay initialTime,
  String? cancelText,
  String? confirmText,
  String? helpText,
  String? errorInvalidText,
  String? hourLabelText,
  String? minuteLabelText,
  String? restorationId,
  TimePickerEntryMode initialEntryMode = TimePickerEntryMode.dial,
  Orientation? orientation,
  EntryModeChangeCallback? onEntryModeChanged,
  Icon? switchToInputEntryModeIcon,
  Icon? switchToTimerEntryModeIcon,
  bool emptyInitialInput = false,
})
```

创建一个 Material Design 时间选择器。

## 实例属性

### cancelText

可选，为取消按钮提供自定义文本。

如果为 null，该按钮使用 [MaterialLocalizations.cancelButtonLabel]。

### confirmText

可选，为确认按钮提供自定义文本。

如果为 null，该按钮使用 [MaterialLocalizations.okButtonLabel]。

### emptyInitialInput

如果为 true 且输入模式为 [TimePickerEntryMode.input]，则小时和分钟字段在启动时为空，而不是预先填充 [initialTime]。

在表盘模式下不起作用。

### errorInvalidText

可选，提供自定义的校验错误文本。

### helpText

可选，为时间选择器的头部提供自定义帮助文本。

### hourLabelText

可选，提供自定义的小时标签文本。

### initialEntryMode

选择器的输入模式：文本输入或表盘。

### initialTime

对话框显示时最初选中的时间。

### minuteLabelText

可选，提供自定义的分钟标签文本。

### onEntryModeChanged

选中的输入模式发生变化时调用的回调。

### orientation

可选的 [orientation] 参数，用于设置显示对话框时使用的 [Orientation]。

默认情况下，方向是根据环境 [MediaQuery] 的 [MediaQueryData.size] 推导得出的：如果尺寸偏高，则使用 [Orientation.portrait]；如果尺寸偏宽，则使用 [Orientation.landscape]。

使用此参数可以覆盖默认设置，强制对话框以纵向或横向模式显示，而不论 [MediaQueryData.size] 的宽高比如何。

### restorationId

用于保存和恢复 [TimePickerDialog] 状态的恢复 ID。

如果非 null，时间选择器会持久化并恢复对话框的状态。

此组件的状态会保存在从周围 [RestorationScope] 中、使用所提供恢复 ID 获取的 [RestorationBucket] 里。

另请参阅：

- [RestorationManager]，解释 Flutter 中状态恢复机制的工作原理。

### switchToInputEntryModeIcon

{@macro material_ui.time_picker.switchToInputEntryModeIcon}

### switchToTimerEntryModeIcon

{@macro material_ui.time_picker.switchToTimerEntryModeIcon}
