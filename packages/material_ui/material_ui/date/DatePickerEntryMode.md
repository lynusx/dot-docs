---
title: DatePickerEntryMode
slug: DatePickerEntryMode-enum
---

日期选择器对话框的日期输入方式。

在 [calendar] 模式下，会显示日历网格，用户点击想要选择的日期即可。在 [input] 模式下，会显示一个 [TextField]，用户可以输入想要选择的日期。

[calendarOnly] 和 [inputOnly] 是上述模式的变体，不允许用户切换到另一种模式。

另请参阅：

- [showDatePicker] 和 [showDateRangePicker]，它们使用此枚举来控制对话框的初始输入方式。

## 枚举值

### calendar

用户从日历网格中选择日期。可以通过在对话框中激活模式切换按钮切换到 [input]。

### input

用户可以通过在文本框中输入来指定日期。

可以通过在对话框中激活模式切换按钮切换到 [calendar]。

### calendarOnly

用户只能从日历网格中选择日期。

没有用于切换到其他模式的界面。

### inputOnly

用户只能通过在文本框中输入来指定日期。

没有用于切换到其他模式的界面。
