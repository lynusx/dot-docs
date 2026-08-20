---
title: CupertinoLocalizations
slug: CupertinoLocalizations-class
---

Defines the localized resource values used by the Cupertino widgets.

See also:

- [DefaultCupertinoLocalizations], the default, English-only, implementation of this interface.

## 静态方法

### of

```dart
CupertinoLocalizations of(BuildContext context)
```

The `CupertinoLocalizations` from the closest [Localizations] instance that encloses the given context.

If no [CupertinoLocalizations] are available in the given `context`, this method throws an exception.

This method is just a convenient shorthand for: `Localizations.of<CupertinoLocalizations>(context, CupertinoLocalizations)!`.

References to the localized resources defined by this class are typically written in terms of this method. For example:

```dart
CupertinoLocalizations.of(context).anteMeridiemAbbreviation;
```

## 实例属性

### alertDialogLabel

no setter
The term used by the system to announce dialog alerts.

### anteMeridiemAbbreviation

no setter
The abbreviation for ante meridiem (before noon) shown in the time picker.

### backButtonLabel

no setter
The label for the back button, used in [CupertinoNavigationBar] and [CupertinoSliverNavigationBar].

### cancelButtonLabel

no setter
The label for the cancel button in modal views, used in [CupertinoNavigationBar] and [CupertinoSliverNavigationBar].

### clearButtonLabel

no setter
The term used for clearing a field.

### collapsedHint

no setter
The semantics hint to describe the [CupertinoExpansionTile] collapsed state.

### copyButtonLabel

no setter
The term used for copying.

### cutButtonLabel

no setter
The term used for cutting.

### datePickerDateOrder

no setter
The order of the date elements that will be shown in [CupertinoDatePicker].

### datePickerDateTimeOrder

no setter
The order of the time elements that will be shown in [CupertinoDatePicker].

### expandedHint

no setter
The semantics hint to describe the [CupertinoExpansionTile] expanded state.

### expansionTileCollapsedHint

no setter
The semantics hint to describe the tap action on a collapsed [CupertinoExpansionTile] on iOS and macOS. This is appended to the [expandedHint] hint to provide a more detailed description of the action, e.g. "Collapsed double tap to expand".

### expansionTileCollapsedTapHint

no setter
The semantics hint to describe the tap action on a collapsed [CupertinoExpansionTile].

### expansionTileExpandedHint

no setter
The semantics hint to describe the tap action on an expanded [CupertinoExpansionTile] on iOS and macOS. This is appended to the [collapsedHint] hint to provide a more detailed description of the action, e.g. "Expanded double tap to collapse".

### expansionTileExpandedTapHint

no setter
The semantics hint to describe the tap action on an expanded [CupertinoExpansionTile].

### lookUpButtonLabel

no setter
The term used for looking up a selection.

### menuDismissLabel

no setter
Label read out by accessibility tools (VoiceOver) for a context menu to indicate that a tap outside dismisses the context menu.

### modalBarrierDismissLabel

no setter
Label read out by accessibility tools (VoiceOver) for a modal barrier to indicate that a tap dismisses the barrier.

A modal barrier can for example be found behind an alert or popup to block user interaction with elements behind it.

### noSpellCheckReplacementsLabel

no setter
Label that appears in the Cupertino toolbar when the spell checker couldn't find any replacements for the current word.

### pasteButtonLabel

no setter
The term used for pasting.

### postMeridiemAbbreviation

no setter
The abbreviation for post meridiem (after noon) shown in the time picker.

### searchTextFieldPlaceholderLabel

no setter
The default placeholder used in [CupertinoSearchTextField].

### searchWebButtonLabel

no setter
The term used for launching a web search on a selection.

### selectAllButtonLabel

no setter
The term used for selecting everything.

### shareButtonLabel

no setter
The term used for launching a web search on a selection.

### timerPickerHourLabels

no setter
All possible hour labels that appears next to the hour picker in [CupertinoTimerPicker]

### timerPickerMinuteLabels

no setter
All possible minute labels that appears next to the minute picker in [CupertinoTimerPicker]

### timerPickerSecondLabels

no setter
All possible second labels that appears next to the second picker in [CupertinoTimerPicker]

### todayLabel

no setter
Label shown in date pickers when the date is today.

## 实例方法

### datePickerDayOfMonth

```dart
String datePickerDayOfMonth(int dayIndex, [int? weekDay])
```

Day of month that is shown in [CupertinoDatePicker] spinner corresponding to the given day index.

If weekDay is provided then it will also show weekday name alongside the numerical day.

Examples: datePickerDayOfMonth(1) in:

- US English: 1
- Korean: 1일 Examples: datePickerDayOfMonth(1, 1) in:

- US English: Mon 1

### datePickerHour

```dart
String datePickerHour(int hour)
```

Hour that is shown in [CupertinoDatePicker] spinner corresponding to the given hour value.

Examples: datePickerHour(1) in:

- US English: 1
- Arabic: ٠١

### datePickerHourSemanticsLabel

```dart
String? datePickerHourSemanticsLabel(int hour)
```

Semantics label for the given hour value in [CupertinoDatePicker].

### datePickerMediumDate

```dart
String datePickerMediumDate(DateTime date)
```

The medium-width date format that is shown in [CupertinoDatePicker] spinner. Abbreviates month and days of week.

Examples:

- US English: Wed Sep 27
- Russian: ср сент. 27

### datePickerMinute

```dart
String datePickerMinute(int minute)
```

Minute that is shown in [CupertinoDatePicker] spinner corresponding to the given minute value.

Examples: datePickerMinute(1) in:

- US English: 01
- Arabic: ٠١

### datePickerMinuteSemanticsLabel

```dart
String? datePickerMinuteSemanticsLabel(int minute)
```

Semantics label for the given minute value in [CupertinoDatePicker].

### datePickerMonth

```dart
String datePickerMonth(int monthIndex)
```

Month that is shown in [CupertinoDatePicker] spinner corresponding to the given month index.

Examples: datePickerMonth(1) in:

- US English: January
- Korean: 1월
- Russian: января

### datePickerStandaloneMonth

```dart
String datePickerStandaloneMonth(int monthIndex)
```

Month that is shown in [CupertinoDatePicker] spinner corresponding to the given month index in [CupertinoDatePickerMode.monthYear] mode.

This is distinct from [datePickerMonth] because in some languages, like Russian, the name of a month takes a different form depending on whether it is preceded by a day or whether it stands alone.

Examples: datePickerMonth(1) in:

- US English: January
- Korean: 1월
- Russian: Январь

### datePickerYear

```dart
String datePickerYear(int yearIndex)
```

Year that is shown in [CupertinoDatePicker] spinner corresponding to the given year index.

Examples: datePickerYear(1) in:

- US English: 2018
- Korean: 2018년

### tabSemanticsLabel

```dart
String tabSemanticsLabel({
  required int tabIndex,
  required int tabCount,
})
```

The accessibility label used on a tab in a [CupertinoTabBar].

This message describes the index of the selected tab and how many tabs there are, e.g. 'tab, 1 of 2' in United States English.

`tabIndex` and `tabCount` must be greater than or equal to one.

### timerPickerHour

```dart
String timerPickerHour(int hour)
```

Hour that is shown in [CupertinoTimerPicker] corresponding to the given hour value.

Examples: timerPickerHour(1) in:

- US English: 1
- Arabic: ١

### timerPickerHourLabel

```dart
String? timerPickerHourLabel(int hour)
```

Label that appears next to the hour picker in [CupertinoTimerPicker] when selected hour value is `hour`. This function will deal with pluralization based on the `hour` parameter.

### timerPickerMinute

```dart
String timerPickerMinute(int minute)
```

Minute that is shown in [CupertinoTimerPicker] corresponding to the given minute value.

Examples: timerPickerMinute(1) in:

- US English: 1
- Arabic: ١

### timerPickerMinuteLabel

```dart
String? timerPickerMinuteLabel(int minute)
```

Label that appears next to the minute picker in [CupertinoTimerPicker] when selected minute value is `minute`. This function will deal with pluralization based on the `minute` parameter.

### timerPickerSecond

```dart
String timerPickerSecond(int second)
```

Second that is shown in [CupertinoTimerPicker] corresponding to the given second value.

Examples: timerPickerSecond(1) in:

- US English: 1
- Arabic: ١

### timerPickerSecondLabel

```dart
String? timerPickerSecondLabel(int second)
```

Label that appears next to the minute picker in [CupertinoTimerPicker] when selected minute value is `second`. This function will deal with pluralization based on the `second` parameter.
