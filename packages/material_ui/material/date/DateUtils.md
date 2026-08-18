---
title: DateUtils
slug: DateUtils-class
---

Utility functions for working with dates.

## 静态方法

### addDaysToDate

```dart
DateTime addDaysToDate(DateTime date, int days)
```

{@template flutter.material.date.addDaysToDate}
Returns a [DateTime] with the added number of days and time set to midnight.
{@endtemplate}

### addMonthsToMonthDate

```dart
DateTime addMonthsToMonthDate(DateTime monthDate, int monthsToAdd)
```

{@template flutter.material.date.addMonthsToMonthDate}
Returns a [DateTime] that is [monthDate] with the added number of months and the day set to 1 and time set to midnight.

For example:

```dart
DateTime date = DateTime(2019, 1, 15);
DateTime futureDate = DateUtils.addMonthsToMonthDate(date, 3);
```

`date` would be January 15, 2019. `futureDate` would be April 1, 2019 since it adds 3 months.
{@endtemplate}

### dateOnly

```dart
DateTime dateOnly(DateTime date)
```

{@template flutter.material.date.dateOnly}
Returns a [DateTime] with the date of the original, but time set to midnight.
{@endtemplate}

### datesOnly

```dart
DateTimeRange datesOnly(DateTimeRange range)
```

{@template flutter.material.date.datesOnly}
Returns a [DateTimeRange] with the dates of the original, but with times set to midnight.

See also:

- [dateOnly], which does the same thing for a single date.
  {@endtemplate}

### firstDayOffset

```dart
int firstDayOffset(
  int year,
  int month,
  MaterialLocalizations localizations,
)
```

{@template flutter.material.date.firstDayOffset}
Computes the offset from the first day of the week that the first day of the [month] falls on.

For example, September 1, 2017 falls on a Friday, which in the calendar localized for United States English appears as:

S M T W T F S _ _ _ _ _ 1 2

The offset for the first day of the months is the number of leading blanks in the calendar, i.e. 5.

The same date localized for the Russian calendar has a different offset, because the first day of week is Monday rather than Sunday:

M T W T F S S _ _ _ _ 1 2 3

So the offset is 4, rather than 5.

This code consolidates the following:

- [DateTime.weekday] provides a 1-based index into days of week, with 1 falling on Monday.
- [MaterialLocalizations.firstDayOfWeekIndex] provides a 0-based index into the [MaterialLocalizations.narrowWeekdays] list.
- [MaterialLocalizations.narrowWeekdays] list provides localized names of days of week, always starting with Sunday and ending with Saturday.
  {@endtemplate}

### getDaysInMonth

```dart
int getDaysInMonth(int year, int month)
```

{@template flutter.material.date.getDaysInMonth}
Returns the number of days in a month, according to the proleptic Gregorian calendar.

This applies the leap year logic introduced by the Gregorian reforms of 1582. It will not give valid results for dates prior to that time.
{@endtemplate}

### isSameDay

```dart
bool isSameDay(DateTime? dateA, DateTime? dateB)
```

{@template flutter.material.date.isSameDay}
Returns true if the two [DateTime] objects have the same day, month, and year, or are both null.
{@endtemplate}

### isSameMonth

```dart
bool isSameMonth(DateTime? dateA, DateTime? dateB)
```

{@template flutter.material.date.isSameMonth}
Returns true if the two [DateTime] objects have the same month and year, or are both null.
{@endtemplate}

### monthDelta

```dart
int monthDelta(DateTime startDate, DateTime endDate)
```

{@template flutter.material.date.monthDelta}
Determines the number of months between two [DateTime] objects.

For example:

```dart
DateTime date1 = DateTime(2019, 6, 15);
DateTime date2 = DateTime(2020, 1, 15);
int delta = DateUtils.monthDelta(date1, date2);
```

The value for `delta` would be `7`.
{@endtemplate}
