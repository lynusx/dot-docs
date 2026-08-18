---
title: Duration
slug: Duration-class
---

两个时间点之间的差值。

`Duration` 是一个带符号的微秒数，表示从一个时间点到另一个时间点的偏移量。可以将 `Duration` 加到 [DateTime] 上，得到相对原时间点偏移了该时长的新时间点。

大多数 duration 是*正值*，表示朝向更晚时间的偏移量。正的 duration 可用于表示延迟、相对当前时刻的未来某一点（如 [Future.delayed] 所用），或表示从过去某个时刻到现在所经过的时间量（如 [Stopwatch.elapsed] 所报告的）。

负的 duration 表示从较晚时间到较早时间的差值，将其加到某个时间上会得到更早的时间。无法使用 [Future.delayed] 等待一段负的时间。

Duration 与日历无关。例如，2 天的 duration 永远等于 48 小时，即使把它加到某个恰好处于夏令时切换时刻的 `DateTime` 上也是如此（参见 [DateTime.add]）。

duration 是一个（正或负的）微秒数。使用 [operator <] 或 [compareTo] 比较时，Duration 就是按这个微秒数来排序的。

尽管名称相同，`Duration` 对象并未实现 ISO 8601 所定义的 "Durations"。具体来说，duration 对象不会分别记录各个传入的分量（例如"天数"或"小时数"），而只是用这些实参来计算相应时间间隔的总长度。

要创建新的 `Duration` 对象，使用此类唯一的构造函数并传入相应实参：

```dart
const fastestMarathon = Duration(hours: 2, minutes: 3, seconds: 2);
```

创建出的 [Duration] 由构造函数所有单个实参之和对应的微秒数决定。

各个属性可以用不同方式访问这同一个数值。[inMicroseconds] 是完整的值；而例如 [inMinutes] 给出的是总 duration 中的整分钟数，其中也包含了以"hours"形式传入、或以值大于等于 60 的"seconds"形式传入而折算出的分钟数。

```dart
const fastestMarathon = Duration(hours: 2, minutes: 0, seconds: 35);
print(fastestMarathon.inDays); // 0
print(fastestMarathon.inHours); // 2
print(fastestMarathon.inMinutes); // 120
print(fastestMarathon.inSeconds); // 7235
print(fastestMarathon.inMilliseconds); // 7235000
```

如果某个 duration 是负值，由它派生出的所有属性都是非正的（除非为零，否则为负）。

```dart
const overDayAgo = Duration(days: -1, hours: -10);
print(overDayAgo.inDays); // -1
print(overDayAgo.inHours); // -34
print(overDayAgo.inMinutes); // -2040
```

使用某个属性（例如 [inDays]）可以获取以指定时间单位表示的 `Duration` 整数值。注意，返回值是向零方向舍入的。例如：

```dart
const aLongWeekend = Duration(hours: 88);
print(aLongWeekend.inDays); // 3
const aLongWeekendAgo = Duration(hours: -88);
print(aLongWeekendAgo.inDays); // -3
```

duration 还提供了算术和比较运算符，全部基于 duration 的微秒偏移量；该类还提供了一组用于在各时间单位间转换的常量。

```dart
const firstHalf = Duration(minutes: 45); // 00:45:00.000000
const secondHalf = Duration(minutes: 45); // 00:45:00.000000
const overTime = Duration(minutes: 30); // 00:30:00.000000
final maxGameTime = firstHalf + secondHalf + overTime;
print(maxGameTime.inMinutes); // 120

// firstHalf 和 secondHalf 的 duration 相同，返回 0。
var result = firstHalf.compareTo(secondHalf);
print(result); // 0

// overTime 的 duration 比 firstHalf 短，返回 < 0。
result = overTime.compareTo(firstHalf);
print(result); // < 0

// secondHalf 的 duration 比 overTime 长，返回 > 0。
result = secondHalf.compareTo(overTime);
print(result); // > 0
```

**另请参阅：**

- [DateTime]，用于表示一个时间点。
- [Stopwatch]，用于测量时间跨度。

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

创建一个新的 [Duration] 对象，其值为所有各分量之和。

单个分量的值可以大于其对应的下一级更大单位所包含的数量。例如，[hours] 可以大于 23。这种情况下，值会向下一级更大单位溢出，因此 26 [hours] 等同于 2 [hours] 加 1 [days]。同样，各分量的值也可以为负，此时会向下一级更大单位借位。

如果总微秒数无法用整数值表示，微秒数可能会溢出并被截断为更小的位数，或者损失精度。

所有实参默认值均为 0。

```dart
const duration = Duration(days: 1, hours: 8, minutes: 56, seconds: 59,
  milliseconds: 30, microseconds: 10);
print(duration); // 32:56:59.030010
```

## 静态属性

### hoursPerDay

每天的小时数。

注意，由于夏令时导致的时区变化，某些日历日的长度可能有所不同。[Duration] 类与日历和时区无关，始终把每天视为 24 小时。

### microsecondsPerDay

每天的微秒数。

### microsecondsPerHour

每小时的微秒数。

### microsecondsPerMillisecond

每毫秒的微秒数。

### microsecondsPerMinute

每分钟的微秒数。

### microsecondsPerSecond

每秒的微秒数。

### millisecondsPerDay

每天的毫秒数。

### millisecondsPerHour

每小时的毫秒数。

### millisecondsPerMinute

每分钟的毫秒数。

### millisecondsPerSecond

每秒的毫秒数。

### minutesPerDay

每天的分钟数。

### minutesPerHour

每小时的分钟数。

### secondsPerDay

每天的秒数。

### secondsPerHour

每小时的秒数。

### secondsPerMinute

每分钟的秒数。

注意，由于闰秒的存在，官方时钟时间中某些分钟的长度可能有所不同。[Duration] 和 [DateTime] 类会忽略闰秒，始终把每分钟视为 60 秒。

### zero

一个空的 duration，表示零时长。

## 实例属性

### hashCode

no setter
duration 的哈希码就是其 [inMicroseconds] 的哈希码。

### inDays

no setter
此 [Duration] 所跨越的整天数。

例如，4 天 3 小时的 duration 有 4 个整天。

```dart
const duration = Duration(days: 4, hours: 3);
print(duration.inDays); // 4
```

负的 duration 具有负的整天数，因此 `(-duration).inDays` = `-(duration.inDays)`。

### inHours

no setter
此 [Duration] 所跨越的整小时数。

返回值可以大于 23。例如，4 天 3 小时的 duration 有 99 个整小时。

```dart
const duration = Duration(days: 4, hours: 3);
print(duration.inHours); // 99 = 4 * 24 + 3
```

负的 duration 具有负的整小时数，因此 `(-duration).inHours` = `-(duration.inHours)`。

### inMicroseconds

此 duration 以微秒表示的时间偏移量。

该值可以大于 999999。例如，9 秒 123 毫秒 678 微秒的 duration 有 9123678 微秒。

```dart
const duration = Duration(seconds: 9, milliseconds: 123,
    microseconds: 567);
print(duration.inMicroseconds); // 9123678
```

### inMilliseconds

no setter
此 [Duration] 所跨越的整毫秒数。

返回值可以大于 999。例如，9 秒 123 毫秒的 duration 有 9125 毫秒。

```dart
const duration = Duration(seconds: 9, milliseconds: 123);
print(duration.inMilliseconds); // 9123 = 9 * 1000 + 123
```

### inMinutes

no setter
此 [Duration] 所跨越的整分钟数。

返回值可以大于 59。例如，3 小时 12 分钟的 duration 有 192 分钟。

```dart
const duration = Duration(hours: 3, minutes: 12);
print(duration.inMinutes); // 192 = 3 * 60 + 12
```

负的 duration 具有负的整分钟数，因此 `(-duration).inMinutes` = `-(duration.inMinutes)`。

### inSeconds

no setter
此 [Duration] 所跨越的整秒数。

返回值可以大于 59。例如，3 分钟 12 秒的 duration 有 192 秒。

```dart
const duration = Duration(minutes: 3, seconds: 12);
print(duration.inSeconds); // 192 = 3 * 60 + 12
```

负的 duration 具有负的整秒数，因此 `(-duration).inSeconds` = `-(duration.inSeconds)`。

### isNegative

no setter
此 [Duration] 是否为负。

负的 [Duration] 表示从较晚时间到较早时间的差值。

## 实例方法

### abs

```dart
Duration abs()
```

一个正的 [Duration]，其绝对长度与此 [Duration] 相同。

返回的 [Duration] 与此 duration 长度相同，但只要有可能就始终为正。

### compareTo

```dart
int compareTo(Duration other)
```

比较此 [Duration] 与 [other]。

如果此 [Duration] 的偏移量小于 [other] 的偏移量，返回负整数；如果大于，返回正整数；如果相等，返回 0。

较长的正 duration 排在较短的正 duration 之后，正 duration 排在负 duration 之后，较短的负 duration 排在较长的负 duration 之后。这等价于比较两个 duration 的 [inMicroseconds]。

`duration1.compareTo(duration2) < 0` 成立，当且仅当 `(someDate + duration1).compareTo(someDate + duration2) < 0` 成立。

### toString

```dart
String toString()
```

此 [Duration] 的字符串表示形式。

一个包含小时、分钟、秒和微秒的字符串，格式为：`H:MM:SS.mmmmmm`。例如：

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

此 [Duration] 按 [factor] 缩放后的结果。

注意，当 [factor] 是 double 且 duration 超过 53 位时，会因双精度浮点运算而损失精度。

### +

```dart
Duration operator +(Duration other)
```

将此 `Duration` 与 [other] 相加，返回一个新的 `Duration` 对象作为和。

### -

```dart
Duration operator -(Duration other)
```

此 duration 的偏移量减去 [other] 的偏移量。

### -

```dart
Duration operator -()
```

创建一个新的 [Duration]，其符号与此 [Duration] 相反。

返回的 [Duration] 与此 duration 绝对长度相同，但只要有可能，符号（如 [isNegative] 所报告的）就会相反。

### <

```dart
bool operator <(Duration other)
```

此 duration 的偏移量是否小于 [other] 的偏移量。

负 duration 的偏移量总是小于正 duration 的偏移量。等价于比较 [inMicroseconds]。

### <=

```dart
bool operator <=(Duration other)
```

此 duration 的偏移量是否不大于 [other] 的偏移量。

负 duration 的偏移量总是小于正 duration 的偏移量。等价于比较 [inMicroseconds]。

### ==

```dart
bool operator ==(Object other)
```

此 [Duration] 是否与 [other] 相等。

如果两个 duration 的微秒数相同（如 [inMicroseconds] 所报告的），则它们相等。

### >

```dart
bool operator >(Duration other)
```

此 duration 的偏移量是否大于 [other] 的偏移量。

负 duration 的偏移量总是小于正 duration 的偏移量。等价于比较 [inMicroseconds]。

### >=

```dart
bool operator >=(Duration other)
```

此 duration 的偏移量是否不小于 [other] 的偏移量。

负 duration 的偏移量总是小于正 duration 的偏移量。等价于比较 [inMicroseconds]。

### ~/

```dart
Duration operator ~/(int quotient)
```

此 duration 的 1/[quotient]。

将此 duration 以微秒为单位的偏移量除以 [quotient]，向零方向舍入，并以此结果作为新 `Duration` 的 [inMicroseconds]。

[quotient] 不能为 `0`。如果为负数，结果等价于先除以其绝对值，再取相反数。
