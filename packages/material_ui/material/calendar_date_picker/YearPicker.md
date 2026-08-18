---
title: YearPicker
slug: YearPicker-class
---

A scrollable grid of years to allow picking a year.

The year picker widget is rarely used directly. Instead, consider using [CalendarDatePicker], or [showDatePicker] which create full date pickers.

See also:

- [CalendarDatePicker], which provides a Material Design date picker interface.

- [showDatePicker], which shows a dialog containing a Material Design date picker.

## 构造函数

### new

```dart
YearPicker({
  Key? key,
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

Creates a year picker.

The [lastDate] must be after the [firstDate].

## 实例属性

### calendarDelegate

{@macro flutter.material.calendar_date_picker.calendarDelegate}

### currentDate

The current date.

This date is subtly highlighted in the picker.

### dragStartBehavior

{@macro flutter.widgets.scrollable.dragStartBehavior}

### firstDate

The earliest date the user is permitted to pick.

### lastDate

The latest date the user is permitted to pick.

### onChanged

Called when the user picks a year.

### selectedDate

The currently selected date.

This date is highlighted in the picker.
