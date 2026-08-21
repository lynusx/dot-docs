---
title: DatePickerDialog
slug: DatePickerDialog-class
---

一个 Material 风格的日期选择器对话框。

它由 [showDatePicker] 在内部使用,也可以直接推入 [Navigator] 栈以启用状态恢复。有关状态恢复的应用示例,请参见 [showDatePicker]。

另请参阅:

- [showDatePicker],一种显示日期选择器的方式。

## 构造函数

### new

```dart
DatePickerDialog({
  super.key,
  DateTime? initialDate,
  required DateTime firstDate,
  required DateTime lastDate,
  DateTime? currentDate,
  DatePickerEntryMode initialEntryMode = DatePickerEntryMode.calendar,
  SelectableDayPredicate? selectableDayPredicate,
  String? cancelText,
  String? confirmText,
  String? helpText,
  DatePickerMode initialCalendarMode = DatePickerMode.day,
  String? errorFormatText,
  String? errorInvalidText,
  String? fieldHintText,
  String? fieldLabelText,
  TextInputType? keyboardType,
  String? restorationId,
  ValueChanged<DatePickerEntryMode>? onDatePickerModeChange,
  Icon? switchToInputEntryModeIcon,
  Icon? switchToCalendarEntryModeIcon,
  EdgeInsets insetPadding = const EdgeInsets.symmetric(
    horizontal: 16.0,
    vertical: 24.0,
  ),
  CalendarDelegate<DateTime> calendarDelegate =
      const GregorianCalendarDelegate(),
})
```

一个 Material 风格的日期选择器对话框。

## 实例属性

### calendarDelegate

{@macro material_ui.calendar_date_picker.calendarDelegate}

### cancelText

取消按钮上显示的文本。

### confirmText

确认按钮上显示的文本。

### currentDate

表示今天的 [DateTime]。它会在日期网格中高亮显示。

### errorFormatText

当输入的日期格式不正确时显示的错误文本。

### errorInvalidText

当日期无效时显示的错误文本。

如果日期早于 [firstDate]、晚于 [lastDate],或未通过 [selectableDayPredicate] 校验,则该日期无效。

### fieldHintText

在 [TextField] 中显示的提示文本。

如果为 null,则默认使用日期格式字符串。例如,en_US 语言环境下为 "mm/dd/yyyy"。

### fieldLabelText

在 [TextField] 中显示的标签文本。

如果为 null,则默认使用表示日期格式字符串的词语。例如,en_US 语言环境下为 "Month, Day, Year"。

### firstDate

用户可选择的最早 [DateTime]。

### helpText

显示在标题顶部的文本。

用于向用户说明他们正在为什么选择日期。

### initialCalendarMode

日历选择器的初始显示方式。

### initialDate

选择器应显示的初始选中 [DateTime]。

如果为 null,则没有选中的日期。必须选择一个日期才能提交对话框。

### initialEntryMode

日期选择器对话框的初始输入方式。

关于可用的不同输入方式详情,请参见 [DatePickerEntryMode]。

### insetPadding

在对话框外部、[MediaQueryData.viewInsets] 之上添加的内边距量。它定义了屏幕边缘与对话框之间的最小间距。

默认值为 `EdgeInsets.symmetric(horizontal: 16.0, vertical: 24.0)`。

### keyboardType

{@template material_ui.datePickerDialog}
[TextField] 的键盘类型。

如果为 null,默认使用 [TextInputType.datetime]
{@endtemplate}

### lastDate

用户可选择的最晚 [DateTime]。

### onDatePickerModeChange

当 [DatePickerDialog] 在 [DatePickerEntryMode.calendar] 与 [DatePickerEntryMode.input] 之间切换时调用。

此回调的一个使用示例:应用可以保存用户偏好的输入方式,并在下次显示日期选择器时用它来初始化 `initialEntryMode` 参数。

### restorationId

用于保存和恢复 [DatePickerDialog] 状态的恢复 ID。

如果非 null,日期选择器将持久化并恢复对话框中已选中的日期。

此组件的状态会使用提供的恢复 ID,持久化保存到从周围的 [RestorationScope] 获取的 [RestorationBucket] 中。

另请参阅:

- [RestorationManager],解释 Flutter 中状态恢复的工作原理。

### selectableDayPredicate

用于完全控制哪些 [DateTime] 可被选中的函数。

### switchToCalendarEntryModeIcon

{@macro material_ui.date_picker.switchToCalendarEntryModeIcon}

### switchToInputEntryModeIcon

{@macro material_ui.date_picker.switchToInputEntryModeIcon}
