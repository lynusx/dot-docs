---
title: showDatePicker
slug: showDatePicker-function
---

```dart
Future<DateTime?> showDatePicker({
  required BuildContext context,
  DateTime? initialDate,
  required DateTime firstDate,
  required DateTime lastDate,
  DateTime? currentDate,
  DatePickerEntryMode initialEntryMode = DatePickerEntryMode.calendar,
  SelectableDayPredicate? selectableDayPredicate,
  String? helpText,
  String? cancelText,
  String? confirmText,
  Locale? locale,
  bool barrierDismissible = true,
  Color? barrierColor,
  String? barrierLabel,
  bool useRootNavigator = true,
  RouteSettings? routeSettings,
  TextDirection? textDirection,
  TransitionBuilder? builder,
  DatePickerMode initialDatePickerMode = DatePickerMode.day,
  String? errorFormatText,
  String? errorInvalidText,
  String? fieldHintText,
  String? fieldLabelText,
  TextInputType? keyboardType,
  Offset? anchorPoint,
  ValueChanged<DatePickerEntryMode>? onDatePickerModeChange,
  Icon? switchToInputEntryModeIcon,
  Icon? switchToCalendarEntryModeIcon,
  CalendarDelegate<DateTime> calendarDelegate =
      const GregorianCalendarDelegate(),
})
```

Shows a dialog containing a Material Design date picker.

The returned [Future] resolves to the date selected by the user when the user confirms the dialog. If the user cancels the dialog, null is returned.

When the date picker is first displayed, if [initialDate] is not null, it will show the month of [initialDate], with [initialDate] selected. Otherwise it will show the [currentDate]'s month.

The [firstDate] is the earliest allowable date. The [lastDate] is the latest allowable date. If [initialDate] is not null, it must either fall between these dates, or be equal to one of them. For each of these [DateTime] parameters, only their dates are considered. Their time fields are ignored. They must all be non-null.

The [currentDate] represents the current day (i.e. today). This date will be highlighted in the day grid. If null, the date of [DateTime.now] will be used.

An optional [initialEntryMode] argument can be used to display the date picker in the [DatePickerEntryMode.calendar] (a calendar month grid) or [DatePickerEntryMode.input] (a text input field) mode. It defaults to [DatePickerEntryMode.calendar].

{@template material_ui.date_picker.switchToInputEntryModeIcon}
An optional [switchToInputEntryModeIcon] argument can be used to display a custom Icon in the corner of the dialog when [DatePickerEntryMode] is [DatePickerEntryMode.calendar]. Clicking on icon changes the [DatePickerEntryMode] to [DatePickerEntryMode.input]. If null, `Icon(useMaterial3 ? Icons.edit_outlined : Icons.edit)` is used.
{@endtemplate}

{@template material_ui.date_picker.switchToCalendarEntryModeIcon}
An optional [switchToCalendarEntryModeIcon] argument can be used to display a custom Icon in the corner of the dialog when [DatePickerEntryMode] is [DatePickerEntryMode.input]. Clicking on icon changes the [DatePickerEntryMode] to [DatePickerEntryMode.calendar]. If null, `Icon(Icons.calendar_today)` is used.
{@endtemplate}

An optional [selectableDayPredicate] function can be passed in to only allow certain days for selection. If provided, only the days that [selectableDayPredicate] returns true for will be selectable. For example, this can be used to only allow weekdays for selection. If provided, it must return true for [initialDate].

{@macro material_ui.calendar_date_picker.calendarDelegate}

The following optional string parameters allow you to override the default text used for various parts of the dialog:

- [helpText], label displayed at the top of the dialog.
- [cancelText], label on the cancel button.
- [confirmText], label on the ok button.
- [errorFormatText], message used when the input text isn't in a proper date format.
- [errorInvalidText], message used when the input text isn't a selectable date.
- [fieldHintText], text used to prompt the user when no text has been entered in the field.
- [fieldLabelText], label for the date text input field.

An optional [locale] argument can be used to set the locale for the date picker. It defaults to the ambient locale provided by [Localizations].

An optional [textDirection] argument can be used to set the text direction ([TextDirection.ltr] or [TextDirection.rtl]) for the date picker. It defaults to the ambient text direction provided by [Directionality]. If both [locale] and [textDirection] are non-null, [textDirection] overrides the direction chosen for the [locale].

The [context], [barrierDismissible], [barrierColor], [barrierLabel], [useRootNavigator] and [routeSettings] arguments are passed to [showDialog], the documentation for which discusses how it is used.

The [builder] parameter can be used to wrap the dialog widget to add inherited widgets like [Theme].

An optional [initialDatePickerMode] argument can be used to have the calendar date picker initially appear in the [DatePickerMode.year] or [DatePickerMode.day] mode. It defaults to [DatePickerMode.day].

{@macro flutter.widgets.RawDialogRoute}

<callout-box>

This sample demonstrates how to create a basic date picker. Tapping the button displays a date picker which returns the selected date.

{@macro material_ui.dartpad_guide}

{@example /example/lib/date_picker/show_date_picker.1.dart#body}

</callout-box>

### State Restoration

Using this method will not enable state restoration for the date picker. In order to enable state restoration for a date picker, use [Navigator.restorablePush] or [Navigator.restorablePushNamed] with [DatePickerDialog].

For more information about state restoration, see [RestorationManager].

{@macro flutter.widgets.RestorationManager}

<callout-box>

This sample demonstrates how to create a restorable Material date picker. This is accomplished by enabling state restoration by specifying [MaterialApp.restorationScopeId] and using [Navigator.restorablePush] to push [DatePickerDialog] when the button is tapped.

{@macro material_ui.dartpad_guide}

{@example /example/lib/date_picker/show_date_picker.0.dart#body}

</callout-box>

See also:

- [showDateRangePicker], which shows a Material Design date range picker used to select a range of dates.
- [CalendarDatePicker], which provides the calendar grid used by the date picker dialog.
- [InputDatePickerFormField], which provides a text input field for entering dates.
- [DisplayFeatureSubScreen], which documents the specifics of how [DisplayFeature]s can split the screen into sub-screens.
- [showTimePicker], which shows a dialog that contains a Material Design time picker.
