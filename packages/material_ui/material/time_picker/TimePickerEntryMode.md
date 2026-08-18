---
title: TimePickerEntryMode
slug: TimePickerEntryMode-enum
---

Interactive input mode of the time picker dialog.

In [TimePickerEntryMode.dial] mode, a clock dial is displayed and the user taps or drags the time they wish to select. In TimePickerEntryMode.input] mode, [TextField]s are displayed and the user types in the time they wish to select.

See also:

- [showTimePicker], a function that shows a [TimePickerDialog] and returns the selected time as a [Future].

## 枚举值

### dial

User picks time from a clock dial.

Can switch to [input] by activating a mode button in the dialog.

### input

User can input the time by typing it into text fields.

Can switch to [dial] by activating a mode button in the dialog.

### dialOnly

User can only pick time from a clock dial.

There is no user interface to switch to another mode.

### inputOnly

User can only input the time by typing it into text fields.

There is no user interface to switch to another mode.
