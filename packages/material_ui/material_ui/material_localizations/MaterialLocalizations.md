---
title: MaterialLocalizations
slug: MaterialLocalizations-class
---

Defines the localized resource values used by the Material widgets.

See also:

- [DefaultMaterialLocalizations], the default, English-only, implementation of this interface.
- [GlobalMaterialLocalizations], which provides material localizations for many languages.

## 静态方法

### of

```dart
MaterialLocalizations of(BuildContext context)
```

The `MaterialLocalizations` from the closest [Localizations] instance that encloses the given context.

If no [MaterialLocalizations] are available in the given `context`, this method throws an exception.

This method is just a convenient shorthand for: `Localizations.of<MaterialLocalizations>(context, MaterialLocalizations)!`.

References to the localized resources defined by this class are typically written in terms of this method. For example:

```dart
tooltip: MaterialLocalizations.of(context).backButtonTooltip,
```

## 实例属性

### alertDialogLabel

no setter
Label read out by accessibility tools (TalkBack or VoiceOver) when an alert dialog widget is opened.

### anteMeridiemAbbreviation

no setter
The abbreviation for ante meridiem (before noon) shown in the time picker.

### backButtonTooltip

no setter
The [BackButton]'s tooltip.

### bottomSheetLabel

no setter
Label for a [BottomSheet], used as the `modalRouteContentName` of the [scrimOnTapHint].

### calendarModeButtonLabel

no setter
Tooltip used for the calendar mode button of the date pickers.

### cancelButtonLabel

no setter
Label for "cancel" buttons and menu items.

### clearButtonTooltip

no setter
The tooltip for the clear button to clear text on [SearchAnchor]'s search view.

### closeButtonLabel

no setter
Label for "close" buttons and menu items.

### closeButtonTooltip

no setter
The [CloseButton]'s tooltip.

### collapsedHint

no setter
The semantics hint to describe the [ExpansionTile] collapsed state.

### collapsedIconTapHint

no setter
The semantics hint to describe the tap action on a collapsed [ExpandIcon].

### continueButtonLabel

no setter
Label for "continue" buttons and menu items.

### copyButtonLabel

no setter
Label for "copy" edit buttons and menu items.

### currentDateLabel

no setter
Label indicating that a given date is the current date.

### cutButtonLabel

no setter
Label for "cut" edit buttons and menu items.

### dateHelpText

no setter
The help text used on an empty [InputDatePickerFormField] to indicate to the user the date format being asked for.

### dateInputLabel

no setter
The label used to describe the text field used in an [InputDatePickerFormField].

### dateOutOfRangeLabel

no setter
Error message displayed to the user when they have entered a date that is outside the valid range for the date picker. [showDateRangePicker].

### datePickerHelpText

no setter
Label used in the header of the date picker dialog created with [showDatePicker].

### dateRangeEndLabel

no setter
The label used for the ending date input field in the date range picker created with [showDateRangePicker].

### dateRangePickerHelpText

no setter
Label used in the header of the date range picker dialog created with [showDateRangePicker].

### dateRangeStartLabel

no setter
The label used for the starting date input field in the date range picker created with [showDateRangePicker].

### dateSeparator

no setter
The character string used to separate the parts of a compact date format (i.e. mm/dd/yyyy has a separator of '/').

### deleteButtonTooltip

no setter
The tooltip for the delete button on a [Chip].

### dialModeButtonLabel

no setter
Tooltip used to put the time picker into [TimePickerEntryMode.dial].

### dialogLabel

no setter
Label read out by accessibility tools (TalkBack or VoiceOver) when a dialog widget is opened.

### drawerLabel

no setter
Label read out by accessibility tools (TalkBack or VoiceOver) when a drawer widget is opened.

### expandedHint

no setter
The semantics hint to describe the [ExpansionTile] expanded state.

### expandedIconTapHint

no setter
The semantics hint to describe the tap action on an expanded [ExpandIcon].

### expansionTileCollapsedHint

no setter
The semantics hint to describe the tap action on a collapsed [ExpansionTile] on iOS and macOS. This is appended to the [expandedHint] hint to provide a more detailed description of the action, e.g. "Collapsed double tap to expand".

### expansionTileCollapsedTapHint

no setter
The semantics hint to describe the tap action on a collapsed [ExpansionTile].

### expansionTileExpandedHint

no setter
The semantics hint to describe the tap action on an expanded [ExpansionTile] on iOS and macOS. This is appended to the [collapsedHint] hint to provide a more detailed description of the action, e.g. "Expanded double tap to collapse".

### expansionTileExpandedTapHint

no setter
The semantics hint to describe the tap action on an expanded [ExpansionTile].

### firstDayOfWeekIndex

no setter
Index of the first day of week, where 0 points to Sunday, and 6 points to Saturday.

This getter is compatible with [narrowWeekdays]. For example:

```dart
 MaterialLocalizations localizations = MaterialLocalizations.of(context);
// The name of the first day of week for the current locale.
String firstDayOfWeek = localizations.narrowWeekdays[localizations.firstDayOfWeekIndex];
```

### firstPageTooltip

no setter
The tooltip for the [PaginatedDataTable]'s "first page" button.

### hideAccountsLabel

no setter
The semantics label used for the button on [UserAccountsDrawerHeader] that hides the list of accounts.

### inputDateModeButtonLabel

no setter
Tooltip used for the text input mode button of the date pickers.

### inputTimeModeButtonLabel

no setter
Tooltip used to put the time picker into [TimePickerEntryMode.input].

### invalidDateFormatLabel

no setter
Error message displayed to the user when they have entered a text string in an [InputDatePickerFormField] that is not in a valid date format.

### invalidDateRangeLabel

no setter
Error message displayed to the user when they have entered an invalid date range in the input mode of the date range picker created with [showDateRangePicker].

### invalidTimeLabel

no setter
Error message for the time picker dialog created with [showTimePicker] when in [TimePickerEntryMode.input].

### keyboardKeyAlt

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.alt].

### keyboardKeyAltGraph

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.altGraph].

### keyboardKeyBackspace

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.backspace].

### keyboardKeyCapsLock

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.capsLock].

### keyboardKeyChannelDown

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.channelDown].

### keyboardKeyChannelUp

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.channelUp].

### keyboardKeyControl

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.control].

### keyboardKeyDelete

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.delete].

### keyboardKeyEject

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.eject].

### keyboardKeyEnd

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.end].

### keyboardKeyEscape

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.escape].

### keyboardKeyFn

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.fn].

### keyboardKeyHome

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.home].

### keyboardKeyInsert

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.insert].

### keyboardKeyMeta

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.meta].

### keyboardKeyMetaMacOs

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.meta] on macOS.

### keyboardKeyMetaWindows

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.meta] on Windows.

### keyboardKeyNumLock

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.numLock].

### keyboardKeyNumpad0

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.numpad0].

### keyboardKeyNumpad1

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.numpad1].

### keyboardKeyNumpad2

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.numpad2].

### keyboardKeyNumpad3

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.numpad3].

### keyboardKeyNumpad4

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.numpad4].

### keyboardKeyNumpad5

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.numpad5].

### keyboardKeyNumpad6

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.numpad6].

### keyboardKeyNumpad7

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.numpad7].

### keyboardKeyNumpad8

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.numpad8].

### keyboardKeyNumpad9

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.numpad9].

### keyboardKeyNumpadAdd

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.numpadAdd].

### keyboardKeyNumpadComma

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.numpadComma].

### keyboardKeyNumpadDecimal

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.numpadDecimal].

### keyboardKeyNumpadDivide

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.numpadDivide].

### keyboardKeyNumpadEnter

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.numpadEnter].

### keyboardKeyNumpadEqual

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.numpadEqual].

### keyboardKeyNumpadMultiply

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.numpadMultiply].

### keyboardKeyNumpadParenLeft

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.numpadParenLeft].

### keyboardKeyNumpadParenRight

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.numpadParenRight].

### keyboardKeyNumpadSubtract

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.numpadSubtract].

### keyboardKeyPageDown

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.pageDown].

### keyboardKeyPageUp

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.pageUp].

### keyboardKeyPower

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.power].

### keyboardKeyPowerOff

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.powerOff].

### keyboardKeyPrintScreen

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.printScreen].

### keyboardKeyScrollLock

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.scrollLock].

### keyboardKeySelect

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.select].

### keyboardKeyShift

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.shift].

### keyboardKeySpace

no setter
The shortcut label for the keyboard key [LogicalKeyboardKey.space].

### lastPageTooltip

no setter
The tooltip for the [PaginatedDataTable]'s "last page" button.

### licensesPageTitle

no setter
Title for the [LicensePage] widget.

### lookUpButtonLabel

no setter
Label for "look up" edit buttons and menu items.

### menuBarMenuLabel

no setter
Label read out by accessibility tools (TalkBack or VoiceOver) when a MenuBarMenu widget is opened.

### menuDismissLabel

no setter
Label read out by accessibility tools (TalkBack or VoiceOver) for a context menu to indicate that a tap dismisses the context menu.

### modalBarrierDismissLabel

no setter
Label read out by accessibility tools (TalkBack or VoiceOver) for a modal barrier to indicate that a tap dismisses the barrier.

A modal barrier can for example be found behind an alert or popup to block user interaction with elements behind it.

### moreButtonTooltip

no setter
The tooltip for the more button on an overflowing text selection menu.

### narrowWeekdays

no setter
List of week day names in narrow format, usually 1- or 2-letter abbreviations of full names.

The list begins with the value corresponding to Sunday and ends with Saturday. Use [firstDayOfWeekIndex] to find the first day of week in this list.

Examples:

- US English: S, M, T, W, T, F, S
- Russian: вс, пн, вт, ср, чт, пт, сб - notice that the list begins with вс (Sunday) even though the first day of week for Russian is Monday.

### nextMonthTooltip

no setter
The tooltip for the [CalendarDatePicker]'s "next month" button.

### nextPageTooltip

no setter
The tooltip for the [PaginatedDataTable]'s "next page" button.

### okButtonLabel

no setter
Label for OK buttons and menu items.

### openAppDrawerTooltip

no setter
The tooltip for the leading [AppBar] menu (a.k.a. 'hamburger') button.

### pasteButtonLabel

no setter
Label for "paste" edit buttons and menu items.

### popupMenuLabel

no setter
Label read out by accessibility tools (TalkBack or VoiceOver) when a popup menu widget is opened.

### postMeridiemAbbreviation

no setter
The abbreviation for post meridiem (after noon) shown in the time picker.

### previousMonthTooltip

no setter
The tooltip for the [CalendarDatePicker]'s "previous month" button.

### previousPageTooltip

no setter
The tooltip for the [PaginatedDataTable]'s "previous page" button.

### refreshIndicatorSemanticLabel

no setter
The default semantics label for a [RefreshIndicator].

### reorderItemDown

no setter
The semantics label used for [ReorderableListView] to reorder an item in the list one space down the list.

### reorderItemLeft

no setter
The semantics label used for [ReorderableListView] to reorder an item in the list one space left in the list.

### reorderItemRight

no setter
The semantics label used for [ReorderableListView] to reorder an item in the list one space right in the list.

### reorderItemToEnd

no setter
The semantics label used for [ReorderableListView] to reorder an item in the list to the end of the list.

### reorderItemToStart

no setter
The semantics label used for [ReorderableListView] to reorder an item in the list to the start of the list.

### reorderItemUp

no setter
The semantics label used for [ReorderableListView] to reorder an item in the list one space up the list.

### rowsPerPageTitle

no setter
Title for the [PaginatedDataTable]'s "rows per page" footer.

### saveButtonLabel

no setter
Label for a 'SAVE' button. Currently used by the full screen mode of the date range picker.

### scanTextButtonLabel

no setter
Label for "scan text" OCR edit buttons and menu items.

### scrimLabel

no setter
Label for the scrim rendered underneath a [BottomSheet].

### scriptCategory

no setter
Defines the localized [TextStyle] geometry for [ThemeData.textTheme].

The [scriptCategory] defines the overall geometry of a [TextTheme] for the [Typography.geometryThemeFor] method in terms of the three language categories defined in https://material.io/go/design-typography.

Generally speaking, font sizes for `ScriptCategory.tall` and `ScriptCategory.dense` scripts - for text styles that are smaller than the title style - are one unit larger than they are for `ScriptCategory.englishLike` scripts.

### searchFieldLabel

no setter
Label indicating that a text field is a search field. This will be used as a hint text in the text field.

### searchWebButtonLabel

no setter
Label for "search web" edit buttons and menu items.

### selectAllButtonLabel

no setter
Label for "select all" edit buttons and menu items.

### selectYearSemanticsLabel

no setter
The semantic label used to announce when the user has entered the year selection mode of the [CalendarDatePicker] which is used in the data picker dialog created with [showDatePicker].

### selectedDateLabel

no setter
The semantics label to describe the selected date in the calendar picker invoked using [showDatePicker].

### shareButtonLabel

no setter
Label for "share" edit buttons and menu items.

### showAccountsLabel

no setter
The semantics label used for the button on [UserAccountsDrawerHeader] that shows the list of accounts.

### showMenuTooltip

no setter
The default [PopupMenuButton] tooltip.

### signedInLabel

no setter
The semantics label used to indicate which account is signed in the [UserAccountsDrawerHeader] widget.

### timePickerDialHelpText

no setter
Label used in the header of the time picker dialog created with [showTimePicker] when in [TimePickerEntryMode.dial].

### timePickerHourLabel

no setter
Label used below the hour text field of the time picker dialog created with [showTimePicker] when in [TimePickerEntryMode.input].

### timePickerHourModeAnnouncement

no setter
The text-to-speech announcement made when a time picker invoked using [showTimePicker] is set to the hour picker mode.

### timePickerInputHelpText

no setter
Label used in the header of the time picker dialog created with [showTimePicker] when in [TimePickerEntryMode.input].

### timePickerMinuteLabel

no setter
Label used below the minute text field of the time picker dialog created with [showTimePicker] when in [TimePickerEntryMode.input].

### timePickerMinuteModeAnnouncement

no setter
The text-to-speech announcement made when a time picker invoked using [showTimePicker] is set to the minute picker mode.

### unspecifiedDate

no setter
The label used to indicate a date that has not been entered or selected yet in the date picker.

### unspecifiedDateRange

no setter
The label used to indicate a date range that has not been entered or selected yet in the date range picker.

### viewLicensesButtonLabel

no setter
Label for the [AboutDialog] button that shows the [LicensePage].

## 实例方法

### aboutListTileTitle

```dart
String aboutListTileTitle(String applicationName)
```

The default title for [AboutListTile].

### dateRangeEndDateSemanticLabel

```dart
String dateRangeEndDateSemanticLabel(String formattedDate)
```

The semantics label used for the selected end date in the date range picker's day grid.

### dateRangeStartDateSemanticLabel

```dart
String dateRangeStartDateSemanticLabel(String formattedDate)
```

The semantics label used for the selected start date in the date range picker's day grid.

### formatCompactDate

```dart
String formatCompactDate(DateTime date)
```

Formats the date in a compact format.

Usually just the numeric values for the for day, month and year are used.

Examples:

- US English: 02/21/2019
- Russian: 21.02.2019

See also:

- [parseCompactDate], which will convert a compact date string to a [DateTime].

### formatDecimal

```dart
String formatDecimal(int number)
```

Formats [number] as a decimal, inserting locale-appropriate thousands separators as necessary.

### formatFullDate

```dart
String formatFullDate(DateTime date)
```

Formats day of week, month, day of month and year in a long-width format.

Does not abbreviate names. Appears in spoken announcements of the date picker invoked using [showDatePicker], when accessibility mode is on.

Examples:

- US English: Wednesday, September 27, 2017
- Russian: Среда, Сентябрь 27, 2017

### formatHour

```dart
String formatHour(
  TimeOfDay timeOfDay, {
  bool alwaysUse24HourFormat = false,
})
```

Formats [TimeOfDay.hour] in the given time of day according to the value of [timeOfDayFormat].

If [alwaysUse24HourFormat] is true, formats hour using [HourFormat.HH] rather than the default for the current locale.

### formatMediumDate

```dart
String formatMediumDate(DateTime date)
```

Formats the date using a medium-width format.

Abbreviates month and days of week. This appears in the header of the date picker invoked using [showDatePicker].

Examples:

- US English: Wed, Sep 27
- Russian: ср, сент. 27

### formatMinute

```dart
String formatMinute(TimeOfDay timeOfDay)
```

Formats [TimeOfDay.minute] in the given time of day according to the value of [timeOfDayFormat].

### formatMonthYear

```dart
String formatMonthYear(DateTime date)
```

Formats the month and the year of the given [date].

The returned string does not contain the day of the month. This appears in the date picker invoked using [showDatePicker].

### formatShortDate

```dart
String formatShortDate(DateTime date)
```

Formats the date using a short-width format.

Includes the abbreviation of the month, the day and year.

Examples:

- US English: Feb 21, 2019
- Russian: 21 февр. 2019 г.

### formatShortMonthDay

```dart
String formatShortMonthDay(DateTime date)
```

Formats the month and day of the given [date].

Examples:

- US English: Feb 21
- Russian: 21 февр.

### formatTimeOfDay

```dart
String formatTimeOfDay(
  TimeOfDay timeOfDay, {
  bool alwaysUse24HourFormat = false,
})
```

Formats [timeOfDay] according to the value of [timeOfDayFormat].

If [alwaysUse24HourFormat] is true, formats hour using [HourFormat.HH] rather than the default for the current locale. This value is usually passed from [MediaQueryData.alwaysUse24HourFormat], which has platform- specific behavior.

### formatYear

```dart
String formatYear(DateTime date)
```

Full unabbreviated year format, e.g. 2017 rather than 17.

### licensesPackageDetailText

```dart
String licensesPackageDetailText(int licenseCount)
```

Subtitle for a package in the [LicensePage] widget.

### pageRowsInfoTitle

```dart
String pageRowsInfoTitle(
  int firstRow,
  int lastRow,
  int rowCount,
  bool rowCountIsApproximate,
)
```

Title for the [PaginatedDataTable]'s row info footer.

### parseCompactDate

```dart
DateTime? parseCompactDate(String? inputString)
```

Converts the given compact date formatted string into a [DateTime].

The format of the string must be a valid compact date format for the given locale. If the text doesn't represent a valid date, `null` will be returned.

See also:

- [formatCompactDate], which will convert a [DateTime] into a string in the compact format.

### remainingTextFieldCharacterCount

```dart
String remainingTextFieldCharacterCount(int remaining)
```

The label for the [TextField]'s character counter.

### scrimOnTapHint

```dart
String scrimOnTapHint(String modalRouteContentName)
```

Hint text announced when tapping on the scrim underneath the content of a modal route.

### selectedRowCountTitle

```dart
String selectedRowCountTitle(int selectedRowCount)
```

Title for the [PaginatedDataTable]'s selected row count header.

### tabLabel

```dart
String tabLabel({required int tabIndex, required int tabCount})
```

The accessibility label used on a tab in a [TabBar].

This message describes the index of the selected tab and how many tabs there are, e.g. 'Tab 1 of 2' in United States English.

`tabIndex` and `tabCount` must be greater than or equal to one.

### timeOfDayFormat

```dart
TimeOfDayFormat timeOfDayFormat({
  bool alwaysUse24HourFormat = false,
})
```

The format used to lay out the time picker.

The documentation for [TimeOfDayFormat] enum values provides details on each supported layout.
