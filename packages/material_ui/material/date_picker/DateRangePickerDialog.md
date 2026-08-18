---
title: DateRangePickerDialog
slug: DateRangePickerDialog-class
---

A Material-style date range picker dialog.

It is used internally by [showDateRangePicker] or can be directly pushed onto the [Navigator] stack to enable state restoration. See [showDateRangePicker] for a state restoration app example.

See also:

- [showDateRangePicker], which is a way to display the date picker.

## 构造函数

### new

```dart
const DateRangePickerDialog({
  Key? key,
  DateTimeRange? initialDateRange,
  required DateTime firstDate,
  required DateTime lastDate,
  DateTime? currentDate,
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

A Material-style date range picker dialog.

## 实例属性

### calendarDelegate

{@macro flutter.material.calendar_date_picker.calendarDelegate}

### cancelText

The label on the cancel button for the text input mode.

If null, the localized value of [MaterialLocalizations.cancelButtonLabel] is used.

### confirmText

The label on the "OK" button for the text input mode.

If null, the localized value of [MaterialLocalizations.okButtonLabel] is used.

### currentDate

no setter
The [currentDate] represents the current day (i.e. today).

This date will be highlighted in the day grid.

If `null`, the date of `calendarDelegate.now()` will be used.

### errorFormatText

The message used when an input text isn't in a proper date format.

If null, the localized value of [MaterialLocalizations.invalidDateFormatLabel] is used.

### errorInvalidRangeText

The message used when the date range is invalid (e.g. start date is after end date).

If null, the localized value of [MaterialLocalizations.invalidDateRangeLabel] is used.

### errorInvalidText

The message used when an input text isn't a selectable date.

If null, the localized value of [MaterialLocalizations.dateOutOfRangeLabel] is used.

### fieldEndHintText

The text used to prompt the user when no text has been entered in the end field.

If null, the localized value of [MaterialLocalizations.dateHelpText] is used.

### fieldEndLabelText

The label for the end date text input field.

If null, the localized value of [MaterialLocalizations.dateRangeEndLabel] is used.

### fieldStartHintText

The text used to prompt the user when no text has been entered in the start field.

If null, the localized value of [MaterialLocalizations.dateHelpText] is used.

### fieldStartLabelText

The label for the start date text input field.

If null, the localized value of [MaterialLocalizations.dateRangeStartLabel] is used.

### firstDate

The earliest allowable date on the date range.

### helpText

The label displayed at the top of the dialog.

If null, the localized value of [MaterialLocalizations.dateRangePickerHelpText] is used.

### initialDateRange

The date range that the date range picker starts with when it opens.

If an initial date range is provided, `initialDateRange.start` and `initialDateRange.end` must both fall between or on [firstDate] and [lastDate]. For all of these [DateTime] values, only their dates are considered. Their time fields are ignored.

If [initialDateRange] is non-null, then it will be used as the initially selected date range. If it is provided, `initialDateRange.start` must be before or on `initialDateRange.end`.

### initialEntryMode

The initial date range picker entry mode.

The date range has two main modes: [DatePickerEntryMode.calendar] (a scrollable calendar month grid) or [DatePickerEntryMode.input] (two text input fields) mode.

It defaults to [DatePickerEntryMode.calendar].

### keyboardType

{@macro flutter.material.datePickerDialog}

### lastDate

The latest allowable date on the date range.

### restorationId

Restoration ID to save and restore the state of the [DateRangePickerDialog].

If it is non-null, the date range picker will persist and restore the date range selected on the dialog.

The state of this widget is persisted in a [RestorationBucket] claimed from the surrounding [RestorationScope] using the provided restoration ID.

See also:

- [RestorationManager], which explains how state restoration works in Flutter.

### saveText

The label on the save button for the fullscreen calendar mode.

If null, the localized value of [MaterialLocalizations.saveButtonLabel] is used.

### selectableDayPredicate

Function to provide full control over which [DateTime] can be selected.

### switchToCalendarEntryModeIcon

{@macro flutter.material.date_picker.switchToCalendarEntryModeIcon}

### switchToInputEntryModeIcon

{@macro flutter.material.date_picker.switchToInputEntryModeIcon}
