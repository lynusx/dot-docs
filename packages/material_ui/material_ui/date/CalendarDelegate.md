---
title: CalendarDelegate
slug: CalendarDelegate-class
---

控制日期选择器中使用的日历系统。

[CalendarDelegate] 定义了选择器内部如何解析、格式化和导航日期。通过提供自定义实现，可以支持不同的日历系统（例如公历、尼泊尔历、伊斯兰历、佛历）。

<callout-box>

此示例演示了如何使用 [CalendarDelegate] 在日期选择器中实现自定义日历系统。

{@macro material_ui.dartpad_guide}

{@example /example/lib/date_picker/custom_calendar_date_picker.0.dart#body}

</callout-box>

另请参阅：

- [GregorianCalendarDelegate]，公历的默认实现。
- [CalendarDatePicker]，使用此委托来管理特定日历的行为。

## 构造函数

### new

```dart
const CalendarDelegate()
```

创建一个日历委托。

## 实例方法

### addDaysToDate

```dart
T addDaysToDate(T date, int days)
```

{@macro material_ui.date.addDaysToDate}

### addMonthsToMonthDate

```dart
T addMonthsToMonthDate(T monthDate, int monthsToAdd)
```

{@macro material_ui.date.addMonthsToMonthDate}

### dateHelpText

```dart
String dateHelpText(MaterialLocalizations localizations)
```

用于空的 [InputDatePickerFormField] 的帮助文字，用于向用户提示所需的日期格式。

### dateOnly

```dart
T dateOnly(T date)
```

{@macro material_ui.date.dateOnly}

### datesOnly

```dart
DateTimeRange<T> datesOnly(DateTimeRange<T> range)
```

{@macro material_ui.date.datesOnly}

### firstDayOffset

```dart
int firstDayOffset(
  int year,
  int month,
  MaterialLocalizations localizations,
)
```

{@macro material_ui.date.firstDayOffset}

### formatCompactDate

```dart
String formatCompactDate(
  T date,
  MaterialLocalizations localizations,
)
```

以紧凑格式格式化日期。

通常只使用日、月、年的数字值。

示例：

- 美式英语：02/21/2019
- 俄语：21.02.2019

另请参阅：

- [parseCompactDate]，可将紧凑格式的日期字符串转换为 [DateTime]。

### formatFullDate

```dart
String formatFullDate(T date, MaterialLocalizations localizations)
```

以完整格式格式化星期几、月份、日期和年份。

不会缩写名称。当开启无障碍模式时，会出现在通过 [showDatePicker] 调起的日期选择器的语音播报中。

示例：

- 美式英语：Wednesday, September 27, 2017
- 俄语：Среда, Сентябрь 27, 2017

### formatMediumDate

```dart
String formatMediumDate(T date, MaterialLocalizations localizations)
```

以中等宽度格式格式化日期。

会缩写月份和星期几。此格式出现在通过 [showDatePicker] 调起的日期选择器的标题中。

示例：

- 美式英语：Wed, Sep 27
- 俄语：ср, сент. 27

### formatMonthYear

```dart
String formatMonthYear(T date, MaterialLocalizations localizations)
```

格式化给定 [date] 的月份和年份。

返回的字符串不包含具体的日。此格式出现在通过 [showDatePicker] 调起的日期选择器中。

### formatShortDate

```dart
String formatShortDate(T date, MaterialLocalizations localizations)
```

以简短格式格式化日期。

包含月份缩写、日和年份。

示例：

- 美式英语：Feb 21, 2019
- 俄语：21 февр. 2019 г.

### formatShortMonthDay

```dart
String formatShortMonthDay(
  T date,
  MaterialLocalizations localizations,
)
```

格式化给定 [date] 的月份和日。

示例：

- 美式英语：Feb 21
- 俄语：21 февр.

### formatYear

```dart
String formatYear(int year, MaterialLocalizations localizations)
```

完整、不缩写的年份格式，例如 2017 而非 17。

### getDay

```dart
T getDay(int year, int month, int day)
```

返回一个 [DateTime]，其年、月、日为给定的 [year]、[month] 和 [day]。

### getDaysInMonth

```dart
int getDaysInMonth(int year, int month)
```

根据日历系统，返回某个月的天数。

### getMonth

```dart
T getMonth(int year, int month)
```

返回一个 [DateTime]，其年、月为给定的 [year] 和 [month]。

### isSameDay

```dart
bool isSameDay(T? dateA, T? dateB)
```

{@macro material_ui.date.isSameDay}

### isSameMonth

```dart
bool isSameMonth(T? dateA, T? dateB)
```

{@macro material_ui.date.isSameMonth}

### monthDelta

```dart
int monthDelta(T startDate, T endDate)
```

{@macro material_ui.date.monthDelta}

### now

```dart
T now()
```

返回一个表示当前日期和时间的 [DateTime]。

### parseCompactDate

```dart
T? parseCompactDate(
  String? inputString,
  MaterialLocalizations localizations,
)
```

将给定的紧凑格式日期字符串转换为 [DateTime]。

字符串的格式必须是给定区域设置下有效的紧凑日期格式。如果文本不能表示有效日期，将返回 `null`。

另请参阅：

- [formatCompactDate]，可将 [DateTime] 转换为紧凑格式的字符串。
