---
title: YearPicker
slug: YearPicker-class
---

一个可滚动的年份网格，供用户选择年份。

年份选择器组件很少直接使用。通常建议使用可创建完整日期选择器的 [CalendarDatePicker] 或 [showDatePicker]。

另请参阅：

- [CalendarDatePicker]：提供 Material Design 日期选择器界面。

- [showDatePicker]：显示一个包含 Material Design 日期选择器的对话框。

## 构造函数

### new

```dart
YearPicker({
  super.key,
  DateTime? currentDate,
  required DateTime firstDate,
  required DateTime lastDate,
  @Deprecated(
    'This parameter has no effect and can be removed. Previously it controlled '
    'the month that was used in "onChanged" when a new year was selected, but '
    'now that role is filled by "selectedDate" instead. '
    'This feature was deprecated after v3.13.0-0.3.pre.',
  )
  DateTime? initialDate,
  required DateTime? selectedDate,
  required ValueChanged<DateTime> onChanged,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  CalendarDelegate<DateTime> calendarDelegate =
      const GregorianCalendarDelegate(),
})
```

创建一个年份选择器。

[lastDate] 必须晚于 [firstDate]。

## 实例属性

### calendarDelegate

{@macro material_ui.calendar_date_picker.calendarDelegate}

### currentDate

当前日期。

此日期在选择器中会有细微的高亮显示。

### dragStartBehavior

{@macro flutter.widgets.scrollable.dragStartBehavior}

### firstDate

用户可以选择的最早日期。

### lastDate

用户可以选择的最晚日期。

### onChanged

用户选择年份时调用。

### selectedDate

当前选中的日期。

此日期会在选择器中高亮显示。
</content>
