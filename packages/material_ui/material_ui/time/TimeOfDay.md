---
title: TimeOfDay
slug: TimeOfDay-class
---

A value representing a time during the day, independent of the date that day might fall on or the time zone.

The time is represented by [hour] and [minute] pair. Once created, both values cannot be changed.

You can create TimeOfDay using the constructor which requires both hour and minute or using [DateTime] object. Hours are specified between 0 and 23, as in a 24-hour clock.

<callout-box>

```dart
TimeOfDay now = TimeOfDay.now();
const TimeOfDay releaseTime = TimeOfDay(hour: 15, minute: 0); // 3:00pm
TimeOfDay roomBooked = TimeOfDay.fromDateTime(DateTime.parse('2018-10-20 16:30:04Z')); // 4:30pm
```

</callout-box>

See also:

- [showTimePicker], which returns this type.
- [MaterialLocalizations], which provides methods for formatting values of this type according to the chosen [Locale].
- [DateTime], which represents date and time, and is subject to eras and time zones.

## 构造函数

### new

```dart
const TimeOfDay({required int hour, required int minute})
```

Creates a time of day.

The [hour] argument must be between 0 and 23, inclusive. The [minute] argument must be between 0 and 59, inclusive.

### fromDateTime

```dart
TimeOfDay.fromDateTime(DateTime time)
```

Creates a time of day based on the given time.

The [hour] is set to the time's hour and the [minute] is set to the time's minute in the timezone of the given [DateTime].

### now

```dart
TimeOfDay.now()
```

Creates a time of day based on the current time.

The [hour] is set to the current hour and the [minute] is set to the current minute in the local time zone.

## 静态属性

### hoursPerDay

The number of hours in one day, i.e. 24.

### hoursPerPeriod

The number of hours in one day period (see also [DayPeriod]), i.e. 12.

### minutesPerHour

The number of minutes in one hour, i.e. 60.

## 实例属性

### hour

The selected hour, in 24 hour time from 0..23.

### hourOfPeriod

no setter
Which hour of the current period (e.g., am or pm) this time is.

For 12AM (midnight) and 12PM (noon) this returns 12.

### minute

The selected minute.

### period

no setter
Whether this time of day is before or after noon.

### periodOffset

no setter
The hour at which the current period starts.

## 实例方法

### compareTo

```dart
int compareTo(TimeOfDay other)
```

override
Compares this [TimeOfDay] object to [other] independent of date.

Does not account for day or sub-minute differences. This means that "00:00" of the next day is still before "23:00" of this day.

A [compareTo] function returns:

- a negative value if this TimeOfDay [isBefore] [other].
- `0` if this DateTime [isAtSameTimeAs] [other], and
- a positive value otherwise (when this TimeOfDay [isAfter] [other]).

### format

```dart
String format(BuildContext context)
```

Returns the localized string representation of this time of day.

This is a shortcut for [MaterialLocalizations.formatTimeOfDay].

### isAfter

```dart
bool isAfter(TimeOfDay other)
```

Whether this [TimeOfDay] occurs later than [other].

Does not account for day or sub-minute differences. This means that "00:00" of the next day is still before "23:00" of this day.

### isAtSameTimeAs

```dart
bool isAtSameTimeAs(TimeOfDay other)
```

Whether this [TimeOfDay] occurs at the same time as [other].

Does not account for day or sub-minute differences. This means that "00:00" of the next day is still before "23:00" of this day.

### isBefore

```dart
bool isBefore(TimeOfDay other)
```

Whether this [TimeOfDay] occurs earlier than [other].

Does not account for day or sub-minute differences. This means that "00:00" of the next day is still before "23:00" of this day.

### replacing

```dart
TimeOfDay replacing({int? hour, int? minute})
```

Returns a new TimeOfDay with the hour and/or minute replaced.
