---
title: showTimePicker
slug: showTimePicker-function
---

```dart
Future<TimeOfDay?> showTimePicker({
  required BuildContext context,
  required TimeOfDay initialTime,
  TransitionBuilder? builder,
  bool barrierDismissible = true,
  Color? barrierColor,
  String? barrierLabel,
  bool useRootNavigator = true,
  TimePickerEntryMode initialEntryMode = TimePickerEntryMode.dial,
  String? cancelText,
  String? confirmText,
  String? helpText,
  String? errorInvalidText,
  String? hourLabelText,
  String? minuteLabelText,
  RouteSettings? routeSettings,
  EntryModeChangeCallback? onEntryModeChanged,
  Offset? anchorPoint,
  Orientation? orientation,
  Icon? switchToInputEntryModeIcon,
  Icon? switchToTimerEntryModeIcon,
  bool emptyInitialInput = false,
})
```

Shows a dialog containing a Material Design time picker.

The returned Future resolves to the time selected by the user when the user closes the dialog. If the user cancels the dialog, null is returned.

<callout-box>

Show a dialog with [initialTime] equal to the current time.

```dart
Future<TimeOfDay?> selectedTime = showTimePicker(
  initialTime: TimeOfDay.now(),
  context: context,
);
```

</callout-box>

The [context], [barrierDismissible], [barrierColor], [barrierLabel], [useRootNavigator] and [routeSettings] arguments are passed to [showDialog], the documentation for which discusses how it is used.

The [builder] parameter can be used to wrap the dialog widget to add inherited widgets like [Localizations.override], [Directionality], or [MediaQuery].

The `initialEntryMode` parameter can be used to determine the initial time entry selection of the picker (either a clock dial or text input).

Optional strings for the [helpText], [cancelText], [errorInvalidText], [hourLabelText], [minuteLabelText] and [confirmText] can be provided to override the default values.

The optional [orientation] parameter sets the [Orientation] to use when displaying the dialog. By default, the orientation is derived from the [MediaQueryData.size] of the ambient [MediaQuery]: wide sizes use the landscape orientation, and tall sizes use the portrait orientation. Use this parameter to override the default and force the dialog to appear in either portrait or landscape mode.

{@template material_ui.time_picker.switchToInputEntryModeIcon}
The optional [switchToInputEntryModeIcon] argument can be used to customize the input method icon that is shown when the [TimePickerEntryMode] is [TimePickerEntryMode.dial].

Defaults to an [Icon] widget with [Icons.keyboard_outlined] as icon.
{@endtemplate}

{@template material_ui.time_picker.switchToTimerEntryModeIcon}
The optional [switchToTimerEntryModeIcon] argument can be used to customize the input method icon that is shown when the [TimePickerEntryMode] is [TimePickerEntryMode.input].

Defaults to an [Icon] widget with [Icons.access_time] as icon.
{@endtemplate}

{@macro flutter.widgets.RawDialogRoute}

By default, the time picker gets its colors from the overall theme's [ColorScheme]. The time picker can be further customized by providing a [TimePickerThemeData] to the overall theme.

<callout-box>

Show a dialog with the text direction overridden to be [TextDirection.rtl].

```dart
Future<TimeOfDay?> selectedTimeRTL = showTimePicker(
  context: context,
  initialTime: TimeOfDay.now(),
  builder: (BuildContext context, Widget? child) {
    return Directionality(
      textDirection: TextDirection.rtl,
      child: child!,
    );
  },
);
```

</callout-box>

<callout-box>

Show a dialog with time unconditionally displayed in 24 hour format.

```dart
Future<TimeOfDay?> selectedTime24Hour = showTimePicker(
  context: context,
  initialTime: const TimeOfDay(hour: 10, minute: 47),
  builder: (BuildContext context, Widget? child) {
    return MediaQuery(
      data: MediaQuery.of(context).copyWith(alwaysUse24HourFormat: true),
      child: child!,
    );
  },
);
```

</callout-box>

<callout-box>

This example illustrates how to open a time picker, and allows exploring some of the variations in the types of time pickers that may be shown.

{@macro material_ui.dartpad_guide}

{@example /example/lib/time_picker/show_time_picker.0.dart#body}

</callout-box>

See also:

- [showDatePicker], which shows a dialog that contains a Material Design date picker.
- [TimePickerThemeData], which allows you to customize the colors, typography, and shape of the time picker.
- [DisplayFeatureSubScreen], which documents the specifics of how [DisplayFeature]s can split the screen into sub-screens.
