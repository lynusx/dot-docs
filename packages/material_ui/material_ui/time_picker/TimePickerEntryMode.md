---
title: TimePickerEntryMode
slug: TimePickerEntryMode-enum
---

时间选择器对话框的交互输入模式。

在 [TimePickerEntryMode.dial] 模式下，会显示一个时钟表盘，用户通过点击或拖动选择所需时间。在 TimePickerEntryMode.input] 模式下，会显示 [TextField]，用户通过输入来选择所需时间。

另请参阅：

- [showTimePicker]，一个显示 [TimePickerDialog] 并将选中的时间以 [Future] 形式返回的函数。

## 枚举值

### dial

用户从时钟表盘上选择时间。

可以通过激活对话框中的模式切换按钮切换到 [input]。

### input

用户可以通过在文本框中输入来选择时间。

可以通过激活对话框中的模式切换按钮切换到 [dial]。

### dialOnly

用户只能从时钟表盘上选择时间。

没有用于切换到其他模式的界面。

### inputOnly

用户只能通过在文本框中输入来选择时间。

没有用于切换到其他模式的界面。
