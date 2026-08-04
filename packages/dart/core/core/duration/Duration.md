---
title: Duration
slug: Duration-class
---

A difference between points in time.

A `Duration` is a signed number of microseconds, which represents an offset from a point in time to another. You can add a `Duration` to a [DateTime], which gives the point in time that is offset by that duration from the original.

Most durations are _positive_ and represent an offset to a later time. A positive duration is useful for representing a delay, a point in the future relative to now (as used by [Future.delayed]), or as a measure of time that has passed from an earlier time until now (as reported by [Stopwatch.elapsed]).

A negative duration is the difference from a later time to an earlier, and adding it to a time gives an earlier time. You cannot wait for a negative amount of time using [Future.delayed].

Durations are independent of calendars. For example, a duration of 2 days is always 48 hours, even when it is added to a `DateTime` just when the time zone is about to make a daylight-savings switch. (See [DateTime.add]).

A duration is a (positive or negative) number of microseconds. Durations are ordered by this number of microseconds when compared using [operator <] or [compareTo].

Despite the same name, a `Duration` object does not implement "Durations" as specified by ISO 8601. In particular, a duration object does not keep track of the individually provided members (such as "days" or "hours"), but only uses these arguments to compute the length of the corresponding time interval.

To create a new `Duration` object, use this class's single constructor giving the appropriate arguments:
```dart
const fastestMarathon = Duration(hours: 2, minutes: 3, seconds: 2);
```
The created [Duration] is defined by the number of microseconds that is the sum of all the individual arguments to the constructor.

Properties can access that single number in different ways. The [inMicroseconds] is the entire value, and, for example, [inMinutes] gives the number of whole minutes in the total duration, which includes any minutes that were provided as "hours" to the constructor or provided as "seconds" with a value of 60 or above.

```dart
const fastestMarathon = Duration(hours: 2, minutes: 0, seconds: 35);
print(fastestMarathon.inDays); // 0
print(fastestMarathon.inHours); // 2
print(fastestMarathon.inMinutes); // 120
print(fastestMarathon.inSeconds); // 7235
print(fastestMarathon.inMilliseconds); // 7235000
```
If a duration is negative, all the properties derived from the duration are non-positive (negative unless they are zero).
```dart
const overDayAgo = Duration(days: -1, hours: -10);
print(overDayAgo.inDays); // -1
print(overDayAgo.inHours); // -34
print(overDayAgo.inMinutes); // -2040
```

Use one of the properties, such as [inDays], to retrieve the integer value of the `Duration` in the specified time unit. Note that the returned value is rounded towards zero. For example,
```dart
const aLongWeekend = Duration(hours: 88);
print(aLongWeekend.inDays); // 3
const aLongWeekendAgo = Duration(hours: -88);
print(aLongWeekendAgo.inDays); // -3
```

A duration also provides arithmetic and comparison operators, all based on the microsecond offset of the duration. and the class provides a set of constants useful for converting between time units.
```dart
const firstHalf = Duration(minutes: 45); // 00:45:00.000000
const secondHalf = Duration(minutes: 45); // 00:45:00.000000
const overTime = Duration(minutes: 30); // 00:30:00.000000
final maxGameTime = firstHalf + secondHalf + overTime;
print(maxGameTime.inMinutes); // 120

// The duration of the firstHalf and secondHalf is the same, returns 0.
var result = firstHalf.compareTo(secondHalf);
print(result); // 0

// Duration of overTime is shorter than firstHalf, returns < 0.
result = overTime.compareTo(firstHalf);
print(result); // < 0

// Duration of secondHalf is longer than overTime, returns > 0.
result = secondHalf.compareTo(overTime);
print(result); // > 0
```

**See also:**
- [DateTime] to represent a point in time.
- [Stopwatch] to measure time-spans.

## 构造函数

### new

```dart
const Duration({
  int days = 0,
  int hours = 0,
  int minutes = 0,
  int seconds = 0,
  int milliseconds = 0,
  int microseconds = 0,
})
```

Creates a new [Duration] object whose value is the sum of all individual parts.

Individual parts can be larger than the number of those parts in the next larger unit. For example, [hours] can be greater than 23. If this happens, the value overflows into the next larger unit, so 26 [hours] is the same as 2 [hours] and one more [days]. Likewise, values can be negative, in which case they underflow and subtract from the next larger unit.

If the total number of microseconds cannot be represented as an integer value, the number of microseconds might overflow and be truncated to a smaller number of bits, or it might lose precision.

All arguments are 0 by default.
```dart
const duration = Duration(days: 1, hours: 8, minutes: 56, seconds: 59,
  milliseconds: 30, microseconds: 10);
print(duration); // 32:56:59.030010
```

## 静态属性

### hoursPerDay
The number of hours per day.

Notice that some calendar days may differ in length because of time zone changes due to daylight saving. The [Duration] class is calendar and time zone agnostic and considers all days to have 24 hours.

### microsecondsPerDay
The number of microseconds per day.

### microsecondsPerHour
The number of microseconds per hour.

### microsecondsPerMillisecond
The number of microseconds per millisecond.

### microsecondsPerMinute
The number of microseconds per minute.

### microsecondsPerSecond
The number of microseconds per second.

### millisecondsPerDay
The number of milliseconds per day.

### millisecondsPerHour
The number of milliseconds per hour.

### millisecondsPerMinute
The number of milliseconds per minute.

### millisecondsPerSecond
The number of milliseconds per second.

### minutesPerDay
The number of minutes per day.

### minutesPerHour
The number of minutes per hour.

### secondsPerDay
The number of seconds per day.

### secondsPerHour
The number of seconds per hour.

### secondsPerMinute
The number of seconds per minute.

Notice that some minutes of official clock time might differ in length because of leap seconds. The [Duration] and [DateTime] classes ignore leap seconds and consider all minutes to have 60 seconds.

### zero
An empty duration, representing zero time.

## 实例属性

### hashCode
no setter
The hash code of a duration is the hash code of its [inMicroseconds].

### inDays
no setter
The number of entire days spanned by this [Duration].

For example, a duration of four days and three hours has four entire days.
```dart
const duration = Duration(days: 4, hours: 3);
print(duration.inDays); // 4
```
A negative duration has a negative number of whole days, so that `(-duration).inDays` = `-(duration.inDays)`.

### inHours
no setter
The number of entire hours spanned by this [Duration].

The returned value can be greater than 23. For example, a duration of four days and three hours has 99 entire hours.
```dart
const duration = Duration(days: 4, hours: 3);
print(duration.inHours); // 99 = 4 * 24 + 3
```
A negative duration has a negative number of whole hours, so that `(-duration).inHours` = `-(duration.inHours)`.

### inMicroseconds
The time offset of this duration in microseconds.

The value can be greater than 999999. For example, a duration of nine seconds, 123 milliseconds and 678 microseconds has 9123678 microseconds.
```dart
const duration = Duration(seconds: 9, milliseconds: 123,
    microseconds: 567);
print(duration.inMicroseconds); // 9123678
```

### inMilliseconds
no setter
The number of whole milliseconds spanned by this [Duration].

The returned value can be greater than 999. For example, a duration of nine seconds and 123 milliseconds has 9125 milliseconds.
```dart
const duration = Duration(seconds: 9, milliseconds: 123);
print(duration.inMilliseconds); // 9123 = 9 * 1000 + 123
```

### inMinutes
no setter
The number of whole minutes spanned by this [Duration].

The returned value can be greater than 59. For example, a duration of three hours and 12 minutes has 192 minutes.
```dart
const duration = Duration(hours: 3, minutes: 12);
print(duration.inMinutes); // 192 = 3 * 60 + 12
```
A negative duration has a negative number of whole minutes, so that `(-duration).inMinutes` = `-(duration.inMinutes)`.

### inSeconds
no setter
The number of whole seconds spanned by this [Duration].

The returned value can be greater than 59. For example, a duration of three minutes and 12 seconds has 192 seconds.
```dart
const duration = Duration(minutes: 3, seconds: 12);
print(duration.inSeconds); // 192 = 3 * 60 + 12
```
A negative duration has a negative number of whole seconds, so that `(-duration).inSeconds` = `-(duration.inSeconds)`.

### isNegative
no setter
Whether this [Duration] is negative.

A negative [Duration] represents the difference from a later time to an earlier time.

## 实例方法

### abs

```dart
Duration abs()
```

A positive [Duration] with the same absolute length as this [Duration].

The returned [Duration] has the same length as this one, but is always positive where possible.

### compareTo

```dart
int compareTo(Duration other)
```

Compares this [Duration] to [other].

Returns a negative integer if this [Duration]'s offset is smaller than that of [other], a positive integer if this duration's offset is greater than that of [other], and 0 if they are equivalent.

A longer positive duration ends after a shorter positive duration, a positive duration ends after a negative duration, and a shorter negative duration ends after a longer negative duration. Equivalent to comparing the [inMicroseconds] of the duration).

It is always the case that `duration1.compareTo(duration2) < 0` if and only if `(someDate + duration1).compareTo(someDate + duration2) < 0`.

### toString

```dart
String toString()
```

A string representation of this [Duration].

A string with hours, minutes, seconds, and microseconds, in the following format: `H:MM:SS.mmmmmm`. For example,
```dart
var d = const Duration(days: 1, hours: 1, minutes: 33, microseconds: 500);
print(d.toString()); // 25:33:00.000500

d = const Duration(hours: 1, minutes: 10, microseconds: 500);
print(d.toString()); // 1:10:00.000500
```

## 操作符

### *

```dart
Duration operator *(num factor)
```

This [Duration] scaled by [factor].

Note that when [factor] is a double, and the duration is greater than 53 bits, precision is lost because of double-precision arithmetic.

### +

```dart
Duration operator +(Duration other)
```

Adds this `Duration` and [other] and returns the sum as a new `Duration` object.

### -

```dart
Duration operator -(Duration other)
```

The offset of this duration minus the offset of [other].

### -

```dart
Duration operator -()
```

Creates a new [Duration] with the opposite  sign of this [Duration].

The returned [Duration] has the absolute length as this one, but has the opposite sign (as reported by [isNegative]) where possible.

### <

```dart
bool operator <(Duration other)
```

Whether this duration's offset is smaller than that of [other].

A negative duration's offset is always smaller than a positive one's. Equivalent to comparing [inMicroseconds]

### <=

```dart
bool operator <=(Duration other)
```

Whether this duration's offset is not greater than that of [other].

A negative duration's offset is always smaller than a positive one's. Equivalent to comparing [inMicroseconds]

### ==

```dart
bool operator ==(Object other)
```

Whether this [Duration] is equivalent to [other].

Durations are equivalent if they have the same number of microseconds, as reported by [inMicroseconds].

### >

```dart
bool operator >(Duration other)
```

Whether this duration's offset is greater than that of [other].

A negative duration's offset is always smaller than a positive one's. Equivalent to comparing [inMicroseconds]

### >=

```dart
bool operator >=(Duration other)
```

Whether this duration's offset is not smaller than that of [other].

A negative duration's offset is always smaller than a positive one's. Equivalent to comparing [inMicroseconds]

### ~/

```dart
Duration operator ~/(int quotient)
```

One-[quotient]th of this duration.

Divides the offset in microseconds of this duration by [quotient] rounding towards zero, and provides a new `Duration` with that as its [inMicroseconds].

The [quotient] must not be `0`. If it is negative, the result is equivalent to dividing by the absolute value and then negating.

