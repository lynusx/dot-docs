---
title: TimeOfDay
slug: TimeOfDay-class
---

表示一天中某个时刻的值，与该时刻所在的具体日期及时区无关。

该时刻由一对 [hour] 与 [minute] 表示。一旦创建，这两个值都不能再更改。

你可以使用同时需要 hour 和 minute 的构造函数来创建 TimeOfDay，也可以基于 [DateTime] 对象创建。小时的取值范围是 0 到 23，与 24 小时制时钟一致。

<callout-box>

```dart
TimeOfDay now = TimeOfDay.now();
const TimeOfDay releaseTime = TimeOfDay(hour: 15, minute: 0); // 3:00pm
TimeOfDay roomBooked = TimeOfDay.fromDateTime(DateTime.parse('2018-10-20 16:30:04Z')); // 4:30pm
```

</callout-box>

另请参阅：

- [showTimePicker]，其返回值即为此类型。
- [MaterialLocalizations]，它提供了根据所选 [Locale] 格式化此类型值的方法。
- [DateTime]，表示日期与时间，会受历法纪元和时区的影响。

## 构造函数

### new

```dart
const TimeOfDay({required int hour, required int minute})
```

创建一个表示一天中某个时刻的 TimeOfDay。

[hour] 参数必须在 0 到 23 之间（含边界）。[minute] 参数必须在 0 到 59 之间（含边界）。

### fromDateTime

```dart
TimeOfDay.fromDateTime(DateTime time)
```

根据给定的时间创建一个 TimeOfDay。

[hour] 会被设为该时间的小时数，[minute] 会被设为该时间的分钟数，均取自给定 [DateTime] 所在的时区。

### now

```dart
TimeOfDay.now()
```

根据当前时间创建一个 TimeOfDay。

[hour] 会被设为本地时区下的当前小时数，[minute] 会被设为当前分钟数。

## 静态属性

### hoursPerDay

一天中的小时数，即 24。

### hoursPerPeriod

一个上午/下午时段中的小时数（另见 [DayPeriod]），即 12。

### minutesPerHour

一小时中的分钟数，即 60。

## 实例属性

### hour

所选的小时数，24 小时制，取值范围为 0 到 23。

### hourOfPeriod

无 setter
表示该时刻在当前时段（上午或下午）中是第几个小时。

对于凌晨 12 点（午夜）和中午 12 点（正午），该值返回 12。

### minute

所选的分钟数。

### period

无 setter
表示该时刻是在正午之前还是之后。

### periodOffset

无 setter
当前时段起始的小时数。

## 实例方法

### compareTo

```dart
int compareTo(TimeOfDay other)
```

override
将此 [TimeOfDay] 对象与 [other] 进行比较，不考虑具体日期。

不会考虑跨天或不足一分钟的差异，因此次日的 "00:00" 仍视为早于当日的 "23:00"。

[compareTo] 函数的返回值：

- 若此 TimeOfDay [isBefore] [other]，返回负值。
- 若此 DateTime [isAtSameTimeAs] [other]，返回 `0`。
- 否则（即此 TimeOfDay [isAfter] [other] 时）返回正值。

### format

```dart
String format(BuildContext context)
```

返回该时刻本地化后的字符串表示。

这是 [MaterialLocalizations.formatTimeOfDay] 的快捷方法。

### isAfter

```dart
bool isAfter(TimeOfDay other)
```

表示此 [TimeOfDay] 是否晚于 [other]。

不会考虑跨天或不足一分钟的差异，因此次日的 "00:00" 仍视为早于当日的 "23:00"。

### isAtSameTimeAs

```dart
bool isAtSameTimeAs(TimeOfDay other)
```

表示此 [TimeOfDay] 是否与 [other] 是同一时刻。

不会考虑跨天或不足一分钟的差异，因此次日的 "00:00" 仍视为早于当日的 "23:00"。

### isBefore

```dart
bool isBefore(TimeOfDay other)
```

表示此 [TimeOfDay] 是否早于 [other]。

不会考虑跨天或不足一分钟的差异，因此次日的 "00:00" 仍视为早于当日的 "23:00"。

### replacing

```dart
TimeOfDay replacing({int? hour, int? minute})
```

返回一个替换了 hour 和/或 minute 后的新 TimeOfDay。
