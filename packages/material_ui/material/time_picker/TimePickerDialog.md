---
title: TimePickerDialog
slug: TimePickerDialog-class
---

A Material Design time picker designed to appear inside a popup dialog.

Pass this widget to [showDialog]. The value returned by [showDialog] is the selected [TimeOfDay] if the user taps the "OK" button, or null if the user taps the "CANCEL" button. The selected time is reported by calling [Navigator.pop].

Use [showTimePicker] to show a dialog already containing a [TimePickerDialog].

## 构造函数

### new

```dart
const TimePickerDialog({
  Key? key,
  required TimeOfDay initialTime,
  String? cancelText,
  String? confirmText,
  String? helpText,
  String? errorInvalidText,
  String? hourLabelText,
  String? minuteLabelText,
  String? restorationId,
  TimePickerEntryMode initialEntryMode = TimePickerEntryMode.dial,
  Orientation? orientation,
  EntryModeChangeCallback? onEntryModeChanged,
  Icon? switchToInputEntryModeIcon,
  Icon? switchToTimerEntryModeIcon,
  bool emptyInitialInput = false,
})
```

Creates a Material Design time picker.

## 实例属性

### cancelText

Optionally provide your own text for the cancel button.

If null, the button uses [MaterialLocalizations.cancelButtonLabel].

### confirmText

Optionally provide your own text for the confirm button.

If null, the button uses [MaterialLocalizations.okButtonLabel].

### emptyInitialInput

If true and entry mode is [TimePickerEntryMode.input], the hour and minute fields will be empty on start instead of pre-filled with [initialTime].

Has no effect in dial mode.

### errorInvalidText

Optionally provide your own validation error text.

### helpText

Optionally provide your own help text to the header of the time picker.

### hourLabelText

Optionally provide your own hour label text.

### initialEntryMode

The entry mode for the picker. Whether it's text input or a dial.

### initialTime

The time initially selected when the dialog is shown.

### minuteLabelText

Optionally provide your own minute label text.

### onEntryModeChanged

Callback called when the selected entry mode is changed.

### orientation

The optional [orientation] parameter sets the [Orientation] to use when displaying the dialog.

By default, the orientation is derived from the [MediaQueryData.size] of the ambient [MediaQuery]. If the aspect of the size is tall, then [Orientation.portrait] is used, if the size is wide, then [Orientation.landscape] is used.

Use this parameter to override the default and force the dialog to appear in either portrait or landscape mode regardless of the aspect of the [MediaQueryData.size].

### restorationId

Restoration ID to save and restore the state of the [TimePickerDialog].

If it is non-null, the time picker will persist and restore the dialog's state.

The state of this widget is persisted in a [RestorationBucket] claimed from the surrounding [RestorationScope] using the provided restoration ID.

See also:

- [RestorationManager], which explains how state restoration works in Flutter.

### switchToInputEntryModeIcon

{@macro flutter.material.time_picker.switchToInputEntryModeIcon}

### switchToTimerEntryModeIcon

{@macro flutter.material.time_picker.switchToTimerEntryModeIcon}
