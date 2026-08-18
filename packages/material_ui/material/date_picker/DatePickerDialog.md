---
title: DatePickerDialog
slug: DatePickerDialog-class
---

A Material-style date picker dialog.

It is used internally by [showDatePicker] or can be directly pushed onto the [Navigator] stack to enable state restoration. See [showDatePicker] for a state restoration app example.

See also:

- [showDatePicker], which is a way to display the date picker.

## 构造函数

### new

```dart
DatePickerDialog({
  Key? key,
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

A Material-style date picker dialog.

## 实例属性

### calendarDelegate

{@macro flutter.material.calendar_date_picker.calendarDelegate}

### cancelText

The text that is displayed on the cancel button.

### confirmText

The text that is displayed on the confirm button.

### currentDate

The [DateTime] representing today. It will be highlighted in the day grid.

### errorFormatText

The error text displayed if the entered date is not in the correct format.

### errorInvalidText

The error text displayed if the date is not valid.

A date is not valid if it is earlier than [firstDate], later than [lastDate], or doesn't pass the [selectableDayPredicate].

### fieldHintText

The hint text displayed in the [TextField].

If this is null, it will default to the date format string. For example, 'mm/dd/yyyy' for en_US.

### fieldLabelText

The label text displayed in the [TextField].

If this is null, it will default to the words representing the date format string. For example, 'Month, Day, Year' for en_US.

### firstDate

The earliest allowable [DateTime] that the user can select.

### helpText

The text that is displayed at the top of the header.

This is used to indicate to the user what they are selecting a date for.

### initialCalendarMode

The initial display of the calendar picker.

### initialDate

The initially selected [DateTime] that the picker should display.

If this is null, there is no selected date. A date must be selected to submit the dialog.

### initialEntryMode

The initial mode of date entry method for the date picker dialog.

See [DatePickerEntryMode] for more details on the different data entry modes available.

### insetPadding

The amount of padding added to [MediaQueryData.viewInsets] on the outside of the dialog. This defines the minimum space between the screen's edges and the dialog.

Defaults to `EdgeInsets.symmetric(horizontal: 16.0, vertical: 24.0)`.

### keyboardType

{@template flutter.material.datePickerDialog}
The keyboard type of the [TextField].

If this is null, it will default to [TextInputType.datetime]
{@endtemplate}

### lastDate

The latest allowable [DateTime] that the user can select.

### onDatePickerModeChange

Called when the [DatePickerDialog] is toggled between [DatePickerEntryMode.calendar],[DatePickerEntryMode.input].

An example of how this callback might be used is an app that saves the user's preferred entry mode and uses it to initialize the `initialEntryMode` parameter the next time the date picker is shown.

### restorationId

Restoration ID to save and restore the state of the [DatePickerDialog].

If it is non-null, the date picker will persist and restore the date selected on the dialog.

The state of this widget is persisted in a [RestorationBucket] claimed from the surrounding [RestorationScope] using the provided restoration ID.

See also:

- [RestorationManager], which explains how state restoration works in Flutter.

### selectableDayPredicate

Function to provide full control over which [DateTime] can be selected.

### switchToCalendarEntryModeIcon

{@macro flutter.material.date_picker.switchToCalendarEntryModeIcon}

### switchToInputEntryModeIcon

{@macro flutter.material.date_picker.switchToInputEntryModeIcon}
