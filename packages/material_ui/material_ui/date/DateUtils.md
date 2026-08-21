---
title: DateUtils
slug: DateUtils-class
---

用于处理日期的实用工具函数。

## 静态方法

### addDaysToDate

```dart
DateTime addDaysToDate(DateTime date, int days)
```

{@template material_ui.date.addDaysToDate}
返回一个增加了指定天数、时间设为午夜的 [DateTime]。
{@endtemplate}

### addMonthsToMonthDate

```dart
DateTime addMonthsToMonthDate(DateTime monthDate, int monthsToAdd)
```

{@template material_ui.date.addMonthsToMonthDate}
返回一个 [DateTime]，它是在 [monthDate] 的基础上增加指定月数，日设为 1，时间设为午夜后的结果。

例如：

```dart
DateTime date = DateTime(2019, 1, 15);
DateTime futureDate = DateUtils.addMonthsToMonthDate(date, 3);
```

`date` 为 2019 年 1 月 15 日。由于增加了 3 个月，`futureDate` 为 2019 年 4 月 1 日。
{@endtemplate}

### dateOnly

```dart
DateTime dateOnly(DateTime date)
```

{@template material_ui.date.dateOnly}
返回一个 [DateTime]，日期与原始值相同，但时间设为午夜。
{@endtemplate}

### datesOnly

```dart
DateTimeRange datesOnly(DateTimeRange range)
```

{@template material_ui.date.datesOnly}
返回一个 [DateTimeRange]，日期与原始值相同，但时间均设为午夜。

另请参阅：

- [dateOnly]，对单个日期执行相同的操作。
  {@endtemplate}

### firstDayOffset

```dart
int firstDayOffset(
  int year,
  int month,
  MaterialLocalizations localizations,
)
```

{@template material_ui.date.firstDayOffset}
计算 [month] 的第一天相对于该周第一天的偏移量。

例如，2017 年 9 月 1 日是星期五，在针对美国英语本地化的日历中显示为：

S M T W T F S _ _ _ _ _ 1 2

月份第一天的偏移量即为日历中前导空白的数量，即 5。

同一日期在俄语日历本地化下的偏移量不同，因为该地区一周的第一天是星期一而非星期日：

M T W T F S S _ _ _ _ 1 2 3

因此偏移量为 4，而不是 5。

这段代码整合了以下内容：

- [DateTime.weekday] 提供了一个从 1 开始的星期索引，其中 1 表示星期一。
- [MaterialLocalizations.firstDayOfWeekIndex] 提供了一个从 0 开始的索引，指向 [MaterialLocalizations.narrowWeekdays] 列表。
- [MaterialLocalizations.narrowWeekdays] 列表提供了本地化的星期名称，始终从星期日开始，到星期六结束。
  {@endtemplate}

### getDaysInMonth

```dart
int getDaysInMonth(int year, int month)
```

{@template material_ui.date.getDaysInMonth}
根据外推公历（proleptic Gregorian calendar），返回某个月的天数。

此计算采用了 1582 年公历改革引入的闰年规则。对于该时间之前的日期，结果将不准确。
{@endtemplate}

### isSameDay

```dart
bool isSameDay(DateTime? dateA, DateTime? dateB)
```

{@template material_ui.date.isSameDay}
如果两个 [DateTime] 对象的日、月、年都相同，或两者都为空，则返回 true。
{@endtemplate}

### isSameMonth

```dart
bool isSameMonth(DateTime? dateA, DateTime? dateB)
```

{@template material_ui.date.isSameMonth}
如果两个 [DateTime] 对象的月和年都相同，或两者都为空，则返回 true。
{@endtemplate}

### monthDelta

```dart
int monthDelta(DateTime startDate, DateTime endDate)
```

{@template material_ui.date.monthDelta}
确定两个 [DateTime] 对象之间相差的月数。

例如：

```dart
DateTime date1 = DateTime(2019, 6, 15);
DateTime date2 = DateTime(2020, 1, 15);
int delta = DateUtils.monthDelta(date1, date2);
```

`delta` 的值为 `7`。
{@endtemplate}
