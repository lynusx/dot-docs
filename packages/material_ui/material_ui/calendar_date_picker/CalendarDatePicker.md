---
title: CalendarDatePicker
slug: CalendarDatePicker-class
---

以网格形式显示给定月份中的每一天，供用户选择日期。

日期会排列成矩形网格，每周的每一天各占一列。此组件还提供控件，用于切换网格所显示的年份和月份。

日历选择器组件很少直接使用。通常建议使用 [showDatePicker]，它会创建一个对话框，其中既使用了此组件，又提供了文本输入选项。

另请参阅：

- [showDatePicker]：创建一个包含 [CalendarDatePicker] 的对话框，并提供可选的紧凑视图，让用户以一行文本形式输入日期。
- [showTimePicker]：显示一个包含 Material Design 时间选择器的对话框。

## 构造函数

### new

```dart
CalendarDatePicker({
  super.key,
  required DateTime? initialDate,
  required DateTime firstDate,
  required DateTime lastDate,
  DateTime? currentDate,
  required ValueChanged<DateTime> onDateChanged,
  ValueChanged<DateTime>? onDisplayedMonthChanged,
  DatePickerMode initialCalendarMode = DatePickerMode.day,
  SelectableDayPredicate? selectableDayPredicate,
  CalendarDelegate<DateTime> calendarDelegate =
      const GregorianCalendarDelegate(),
})
```

创建一个日历日期选择器。

它会显示 [initialDate] 所在月份的日期网格；如果 [initialDate] 为 null，则显示 [currentDate] 所在月份的日期网格。如果 [initialDate] 不为 null，其所指示的日期会被选中。

可以使用可选的 [onDisplayedMonthChanged] 回调来追踪当前显示的月份。

用户界面提供了切换所显示月份年份的方式。默认会显示日期网格，但可以将 [initialCalendarMode] 设为 [DatePickerMode.year]，改为从年份选择界面开始。

[lastDate] 必须晚于或等于 [firstDate]。

如果提供了 [initialDate]，它必须在 [firstDate] 与 [lastDate] 之间，或与其中之一相等。

[currentDate] 表示当前这一天（即今天）。这个日期会在日期网格中高亮显示。如果为 null，则使用 `DateTime.now()` 的日期。

如果 [selectableDayPredicate] 和 [initialDate] 都不为 null，[selectableDayPredicate] 对 [initialDate] 必须返回 `true`。

{@template material_ui.calendar_date_picker.calendarDelegate}
[calendarDelegate] 控制选择器内日期的解释、格式化和导航方式。通过提供自定义实现，可以支持尼泊尔历、伊斯兰历、佛历等其他历法系统。默认为 [GregorianCalendarDelegate]。
{@endtemplate}

## 实例属性

### calendarDelegate

{@macro material_ui.calendar_date_picker.calendarDelegate}

### currentDate

表示今天的 [DateTime]。它会在日期网格中高亮显示。

### firstDate

用户可以选择的最早允许 [DateTime]。

### initialCalendarMode

日历选择器的初始显示模式。

之后再修改此值不会产生任何效果。要更改日历模式，需要更改 [key] 以创建一个新的 [CalendarDatePicker] 实例，并为该组件提供新的 [initialCalendarMode]。这样会重置组件的交互状态。

### initialDate

选择器应显示的初始选中 [DateTime]。

之后再修改此值不会产生任何效果。要更改选中的日期，需要更改 [key] 以创建一个新的 [CalendarDatePicker] 实例，并为该组件提供新的 [initialDate]。这样会重置组件的交互状态。

### lastDate

用户可以选择的最晚允许 [DateTime]。

### onDateChanged

用户在选择器中选择日期时调用。

### onDisplayedMonthChanged

用户在选择器中导航到新的月份/年份时调用。

### selectableDayPredicate

用于完全控制日历中哪些日期可以被选择的函数。
</content>
