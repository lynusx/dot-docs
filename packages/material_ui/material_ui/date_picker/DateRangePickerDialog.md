---
title: DateRangePickerDialog
slug: DateRangePickerDialog-class
---

一个 Material 风格的日期范围选择器对话框。

它由 [showDateRangePicker] 在内部使用,也可以直接推入 [Navigator] 栈以启用状态恢复。有关状态恢复的应用示例,请参见 [showDateRangePicker]。

另请参阅:

- [showDateRangePicker],一种显示日期选择器的方式。

## 构造函数

### new

```dart
const DateRangePickerDialog({
  super.key,
  DateTimeRange? initialDateRange,
  required DateTime firstDate,
  required DateTime lastDate,
  DateTime? _currentDate,
  DatePickerEntryMode initialEntryMode = DatePickerEntryMode.calendar,
  String? helpText,
  String? cancelText,
  String? confirmText,
  String? saveText,
  String? errorInvalidRangeText,
  String? errorFormatText,
  String? errorInvalidText,
  String? fieldStartHintText,
  String? fieldEndHintText,
  String? fieldStartLabelText,
  String? fieldEndLabelText,
  TextInputType keyboardType = TextInputType.datetime,
  String? restorationId,
  Icon? switchToInputEntryModeIcon,
  Icon? switchToCalendarEntryModeIcon,
  SelectableDayForRangePredicate? selectableDayPredicate,
  CalendarDelegate<DateTime> calendarDelegate =
      const GregorianCalendarDelegate(),
})
```

一个 Material 风格的日期范围选择器对话框。

## 实例属性

### calendarDelegate

{@macro material_ui.calendar_date_picker.calendarDelegate}

### cancelText

文本输入模式下取消按钮上的标签。

如果为 null,则使用 [MaterialLocalizations.cancelButtonLabel] 的本地化值。

### confirmText

文本输入模式下"确定"按钮上的标签。

如果为 null,则使用 [MaterialLocalizations.okButtonLabel] 的本地化值。

### currentDate

无 setter
[currentDate] 表示当前日期(即今天)。

该日期会在日期网格中高亮显示。

如果为 `null`,则使用 `calendarDelegate.now()` 得到的日期。

### errorFormatText

当输入文本不是正确的日期格式时使用的提示信息。

如果为 null,则使用 [MaterialLocalizations.invalidDateFormatLabel] 的本地化值。

### errorInvalidRangeText

当日期范围无效时(例如起始日期晚于结束日期)使用的提示信息。

如果为 null,则使用 [MaterialLocalizations.invalidDateRangeLabel] 的本地化值。

### errorInvalidText

当输入文本不是可选日期时使用的提示信息。

如果为 null,则使用 [MaterialLocalizations.dateOutOfRangeLabel] 的本地化值。

### fieldEndHintText

当结束日期字段中未输入任何文本时,用于提示用户的文本。

如果为 null,则使用 [MaterialLocalizations.dateHelpText] 的本地化值。

### fieldEndLabelText

结束日期文本输入字段的标签。

如果为 null,则使用 [MaterialLocalizations.dateRangeEndLabel] 的本地化值。

### fieldStartHintText

当起始日期字段中未输入任何文本时,用于提示用户的文本。

如果为 null,则使用 [MaterialLocalizations.dateHelpText] 的本地化值。

### fieldStartLabelText

起始日期文本输入字段的标签。

如果为 null,则使用 [MaterialLocalizations.dateRangeStartLabel] 的本地化值。

### firstDate

日期范围中允许的最早日期。

### helpText

显示在对话框顶部的标签。

如果为 null,则使用 [MaterialLocalizations.dateRangePickerHelpText] 的本地化值。

### initialDateRange

日期范围选择器打开时的初始日期范围。

如果提供了初始日期范围,`initialDateRange.start` 和 `initialDateRange.end` 都必须落在 [firstDate] 和 [lastDate] 之间(含边界)。对于所有这些 [DateTime] 值,只考虑其日期部分,时间字段会被忽略。

如果 [initialDateRange] 非 null,则会将其作为初始选中的日期范围。如果提供该值,`initialDateRange.start` 必须早于或等于 `initialDateRange.end`。

### initialEntryMode

日期范围选择器的初始输入方式。

日期范围选择器有两种主要模式:[DatePickerEntryMode.calendar](可滚动的日历月份网格)或 [DatePickerEntryMode.input](两个文本输入字段)模式。

默认值为 [DatePickerEntryMode.calendar]。

### keyboardType

{@macro material_ui.datePickerDialog}

### lastDate

日期范围中允许的最晚日期。

### restorationId

用于保存和恢复 [DateRangePickerDialog] 状态的恢复 ID。

如果非 null,日期范围选择器将持久化并恢复对话框中已选中的日期范围。

此组件的状态会使用提供的恢复 ID,持久化保存到从周围的 [RestorationScope] 获取的 [RestorationBucket] 中。

另请参阅:

- [RestorationManager],解释 Flutter 中状态恢复的工作原理。

### saveText

全屏日历模式下保存按钮上的标签。

如果为 null,则使用 [MaterialLocalizations.saveButtonLabel] 的本地化值。

### selectableDayPredicate

用于完全控制哪些 [DateTime] 可被选中的函数。

### switchToCalendarEntryModeIcon

{@macro material_ui.date_picker.switchToCalendarEntryModeIcon}

### switchToInputEntryModeIcon

{@macro material_ui.date_picker.switchToInputEntryModeIcon}
