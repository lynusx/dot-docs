---
title: CalendarDelegate
slug: CalendarDelegate-class
---

Controls the calendar system used in the date picker.

A [CalendarDelegate] defines how dates are interpreted, formatted, and navigated within the picker. Different calendar systems (e.g., Gregorian, Nepali, Hijri, Buddhist) can be supported by providing custom implementations.

{@tool dartpad}
This example demonstrates how a [CalendarDelegate] is used to implement a custom calendar system in the date picker.

** See code in examples/api/lib/material/date_picker/custom_calendar_date_picker.0.dart **
{@end-tool}

See also:

- [GregorianCalendarDelegate], the default implementation for the Gregorian calendar.
- [CalendarDatePicker], which uses this delegate to manage calendar-specific behavior.

## 构造函数

### new

```dart
const CalendarDelegate()
```

Creates a calendar delegate.

## 实例方法

### addDaysToDate

```dart
T addDaysToDate(T date, int days)
```

{@macro flutter.material.date.addDaysToDate}

### addMonthsToMonthDate

```dart
T addMonthsToMonthDate(T monthDate, int monthsToAdd)
```

{@macro flutter.material.date.addMonthsToMonthDate}

### dateHelpText

```dart
String dateHelpText(MaterialLocalizations localizations)
```

The help text used on an empty [InputDatePickerFormField] to indicate to the user the date format being asked for.

### dateOnly

```dart
T dateOnly(T date)
```

{@macro flutter.material.date.dateOnly}

### datesOnly

```dart
DateTimeRange<T> datesOnly(DateTimeRange<T> range)
```

{@macro flutter.material.date.datesOnly}

### firstDayOffset

```dart
int firstDayOffset(
  int year,
  int month,
  MaterialLocalizations localizations,
)
```

{@macro flutter.material.date.firstDayOffset}

### formatCompactDate

```dart
String formatCompactDate(
  T date,
  MaterialLocalizations localizations,
)
```

Formats the date in a compact format.

Usually just the numeric values for the for day, month and year are used.

Examples:

- US English: 02/21/2019
- Russian: 21.02.2019

See also:

- [parseCompactDate], which will convert a compact date string to a [DateTime].

### formatFullDate

```dart
String formatFullDate(T date, MaterialLocalizations localizations)
```

Formats day of week, month, day of month and year in a long-width format.

Does not abbreviate names. Appears in spoken announcements of the date picker invoked using [showDatePicker], when accessibility mode is on.

Examples:

- US English: Wednesday, September 27, 2017
- Russian: Среда, Сентябрь 27, 2017

### formatMediumDate

```dart
String formatMediumDate(T date, MaterialLocalizations localizations)
```

Formats the date using a medium-width format.

Abbreviates month and days of week. This appears in the header of the date picker invoked using [showDatePicker].

Examples:

- US English: Wed, Sep 27
- Russian: ср, сент. 27

### formatMonthYear

```dart
String formatMonthYear(T date, MaterialLocalizations localizations)
```

Formats the month and the year of the given [date].

The returned string does not contain the day of the month. This appears in the date picker invoked using [showDatePicker].

### formatShortDate

```dart
String formatShortDate(T date, MaterialLocalizations localizations)
```

Formats the date using a short-width format.

Includes the abbreviation of the month, the day and year.

Examples:

- US English: Feb 21, 2019
- Russian: 21 февр. 2019 г.

### formatShortMonthDay

```dart
String formatShortMonthDay(
  T date,
  MaterialLocalizations localizations,
)
```

Formats the month and day of the given [date].

Examples:

- US English: Feb 21
- Russian: 21 февр.

### formatYear

```dart
String formatYear(int year, MaterialLocalizations localizations)
```

Full unabbreviated year format, e.g. 2017 rather than 17.

### getDay

```dart
T getDay(int year, int month, int day)
```

Returns a [DateTime] with the given [year], [month], and [day].

### getDaysInMonth

```dart
int getDaysInMonth(int year, int month)
```

Returns the number of days in a month, according to the calendar system.

### getMonth

```dart
T getMonth(int year, int month)
```

Returns a [DateTime] with the given [year] and [month].

### isSameDay

```dart
bool isSameDay(T? dateA, T? dateB)
```

{@macro flutter.material.date.isSameDay}

### isSameMonth

```dart
bool isSameMonth(T? dateA, T? dateB)
```

{@macro flutter.material.date.isSameMonth}

### monthDelta

```dart
int monthDelta(T startDate, T endDate)
```

{@macro flutter.material.date.monthDelta}

### now

```dart
T now()
```

Returns a [DateTime] representing the current date and time.

### parseCompactDate

```dart
T? parseCompactDate(
  String? inputString,
  MaterialLocalizations localizations,
)
```

Converts the given compact date formatted string into a [DateTime].

The format of the string must be a valid compact date format for the given locale. If the text doesn't represent a valid date, `null` will be returned.

See also:

- [formatCompactDate], which will convert a [DateTime] into a string in the compact format.
