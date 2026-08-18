---
title: DateTime
slug: DateTime-class
---

一个时间点，例如格林尼治标准时间 1969 年 7 月 20 日晚上 8 点 18 分。

DateTime 可以表示与纪元（UTC 时间 1970 年 1 月 1 日）相距最多 100000000 天的时间值，即公元前 271821 年 4 月 20 日到公元 275760 年 9 月 13 日之间。

可以使用其中一个构造函数来创建 `DateTime` 对象，也可以解析符合 ISO 8601 子集格式的字符串来创建。**注意：** 小时数的取值范围是 0 到 23，采用 24 小时制。

例如：

```dart
final now = DateTime.now();
final berlinWallFell = DateTime.utc(1989, 11, 9);
final moonLanding = DateTime.parse('1969-07-20 20:18:04Z'); // 晚上 8 点 18 分
```

`DateTime` 对象要么锚定在 UTC 时区，要么锚定在对象创建时所在计算机的本地时区。

一旦创建，`DateTime` 对象的值和时区都不能再被修改。

可以使用各个属性获取 `DateTime` 对象中的单个时间分量。

```
print(berlinWallFell.year); // 1989
print(berlinWallFell.month); // 11
print(berlinWallFell.day); // 9
print(moonLanding.hour); // 20
print(moonLanding.minute); // 18
```

为了方便和提高可读性，`DateTime` 类为每个"日"和"月"名称都提供了一个常量——例如 [august] 和 [friday]。可以使用这些常量提升代码可读性：

```dart
final berlinWallFell = DateTime.utc(1989, DateTime.november, 9);
print(DateTime.november); // 11
assert(berlinWallFell.month == DateTime.november);
assert(berlinWallFell.weekday == DateTime.thursday);
```

`day` 和 `month` 的取值从 1 开始，一周从 `Monday`（星期一）开始，也就是说常量 [january] 和 [monday] 的值都是 1。

## 使用 UTC 和本地时间

除非显式地在 UTC 时区创建，否则 `DateTime` 对象默认处于本地时区。使用 [isUtc] 可以判断某个 `DateTime` 对象是否基于 UTC。

```dart
final dDay = DateTime.utc(1944, 6, 6);
print(dDay.isUtc); // true

final dDayLocal = DateTime(1944, 6, 6);
print(dDayLocal.isUtc); // false
```

使用 [toLocal] 和 [toUtc] 方法，可以获取在另一个时区下与之等价的日期/时间值。

```
final localDay = dDay.toLocal(); // 例如 1944-06-06 02:00:00.000
print(localDay.isUtc); // false

final utcFromLocal = localDay.toUtc(); // 1944-06-06 00:00:00.000Z
print(utcFromLocal.isUtc); // true
```

使用 [timeZoneName] 可以获取 `DateTime` 对象所在时区的缩写名称。

```
print(dDay.timeZoneName); // UTC
print(localDay.timeZoneName); // 例如 EET
```

调用 [timeZoneOffset] 可以获取 UTC 与某个 `DateTime` 对象所在时区之间的差值。

```
print(dDay.timeZoneOffset); // 0:00:00.000000
print(localDay.timeZoneOffset); // 例如 2:00:00.000000
```

## 比较 DateTime 对象

`DateTime` 类提供了按时间先后比较 `DateTime` 的方法，例如 [isAfter]、[isBefore] 和 [isAtSameMomentAs]。

```
print(berlinWallFell.isAfter(moonLanding)); // true
print(berlinWallFell.isBefore(moonLanding)); // false
print(dDay.isAtSameMomentAs(localDay)); // true
```

## 将 DateTime 与 Duration 配合使用

结合 [Duration] 对象使用 [add] 和 [subtract] 方法，可以基于一个已有的 `DateTime` 对象创建新对象。例如，要计算 36 小时后的那个时间点，可以这样写：

```dart
final now = DateTime.now();
final later = now.add(const Duration(hours: 36));
```

要计算两个 `DateTime` 对象之间相隔多长时间，使用 [difference]，它会返回一个 [Duration] 对象：

```
final difference = berlinWallFell.difference(moonLanding);
print(difference.inDays); // 7416
```

处于不同时区的两个日期之间的差值，只是这两个时间点之间相隔的纳秒数，并不考虑日历上的天数。这意味着，如果两者之间存在夏令时切换，本地时间下两个午夜之间的差值可能会小于二者相隔天数乘以 24 小时。如果用澳大利亚本地时间计算上面的差值，结果是 7415 天 23 小时，而 `inDays` 只会报告 7415 这个整数天数。

## 其他资源

- 参见 [Duration]，用于表示一段时间跨度。
- 参见 [Stopwatch]，用于测量时间跨度。
- `DateTime` 类不提供国际化支持。如需为代码添加国际化，请使用 [intl](https://pub.dev/packages/intl) 包。

## 构造函数

### new

```dart
DateTime(
  int year, [
  int month = 1,
  int day = 1,
  int hour = 0,
  int minute = 0,
  int second = 0,
  int millisecond = 0,
  int microsecond = 0,
])
```

构造一个位于本地时区的 [DateTime] 实例。

例如，要创建一个表示 2017 年 9 月 7 日下午 5 点 30 分的 `DateTime` 对象：

```dart
final dentistAppointment = DateTime(2017, 9, 7, 17, 30);
```

### fromMicrosecondsSinceEpoch

```dart
DateTime.fromMicrosecondsSinceEpoch(
  int microsecondsSinceEpoch, {
  bool isUtc = false,
})
```

使用给定的 [microsecondsSinceEpoch] 构造一个新的 [DateTime] 实例。

如果 [isUtc] 为 false，该日期将处于本地时区。

构造出的 [DateTime] 表示在给定时区（本地或 UTC）下，1970-01-01T00:00:00Z 加上 [microsecondsSinceEpoch] 微秒后的时刻。

```dart
final newYearsEve =
    DateTime.fromMicrosecondsSinceEpoch(1640979000000000, isUtc:true);
print(newYearsEve); // 2021-12-31 19:30:00.000Z
```

### fromMillisecondsSinceEpoch

```dart
DateTime.fromMillisecondsSinceEpoch(
  int millisecondsSinceEpoch, {
  bool isUtc = false,
})
```

使用给定的 [millisecondsSinceEpoch] 构造一个新的 [DateTime] 实例。

如果 [isUtc] 为 false，该日期将处于本地时区。

构造出的 [DateTime] 表示在给定时区（本地或 UTC）下，1970-01-01T00:00:00Z 加上 [millisecondsSinceEpoch] 毫秒后的时刻。

```dart
final newYearsDay =
    DateTime.fromMillisecondsSinceEpoch(1641031200000, isUtc:true);
print(newYearsDay); // 2022-01-01 10:00:00.000Z
```

### now

```dart
DateTime.now()
```

使用本地时区的当前日期和时间构造一个 [DateTime] 实例。

```dart
final now = DateTime.now();
```

### timestamp

```dart
DateTime.timestamp()
```

使用当前 UTC 日期和时间构造一个 [DateTime]。

```dart
final mark = DateTime.timestamp();
```

### utc

```dart
DateTime.utc(
  int year, [
  int month = 1,
  int day = 1,
  int hour = 0,
  int minute = 0,
  int second = 0,
  int millisecond = 0,
  int microsecond = 0,
])
```

构造一个位于 UTC 时区的 [DateTime] 实例。

```dart
final moonLanding = DateTime.utc(1969, 7, 20, 20, 18, 04);
```

处理日期或历史事件时，最好使用 UTC 时区的 DateTime，因为它们不受夏令时切换和本地时区的影响。

## 静态方法

### parse

```dart
DateTime parse(String formattedString)
```

根据 [formattedString] 构造一个新的 [DateTime] 实例。

如果输入字符串无法解析，抛出 [FormatException]。

该函数解析 ISO 8601 的一个子集，其中包含 RFC 3339 所接受的子集。

当前接受的输入格式包括：

- 日期：一个带符号的 4 到 6 位年份、两位月份和两位日期，可以用 `-` 字符分隔（可选）。例如：`"19700101"`、`"-0004-12-24"`、`"81030-04-01"`。
- 可选的时间部分，与日期部分之间用 `T` 或空格分隔。时间部分是两位小时，之后可选地跟两位分钟、两位秒，再之后可选地跟一个 `.` 或 `,`，后面至少接一位秒的小数部分。分钟和秒可以用 `:` 与前面的部分分隔。例如：`"12"`、`"12:30:24.124"`、`"12:30:24,124"`、`"123010.50"`。
- 可选的时区偏移部分，可能与前面的部分用空格分隔。时区可以是 `z` 或 `Z`，也可以是带符号的两位小时部分，加上可选的两位分钟部分。符号必须是 `+` 或 `-`，且不能省略。分钟可以用 `:` 与小时分隔。例如：`"Z"`、`"-10"`、`"+01:30"`、`"+1130"`。

这也包括 [toString] 和 [toIso8601String] 的输出，它们能被解析回一个与原对象时间相同的 `DateTime` 对象。

结果始终是本地时间或 UTC 时间。如果指定了 UTC 以外的时区偏移，该时间会被转换为等价的 UTC 时间。

可接受的字符串示例：

- `"2012-02-27"`
- `"2012-02-27 13:27:00"`
- `"2012-02-27 13:27:00.123456789z"`
- `"2012-02-27 13:27:00,123456789z"`
- `"20120227 13:27:00"`
- `"20120227T132700"`
- `"20120227"`
- `"+20120227"`
- `"2012-02-27T14Z"`
- `"2012-02-27T14+00:00"`
- `"-123450101 00:00:00 Z"`：对应公元前 12345 年。
- `"2002-02-27T14:00:00-0500"`：等同于 `"2002-02-27T19:00:00Z"`。

此方法接受超出范围的分量值，并将其解释为向下一级更大分量的溢出。例如，`"2020-01-42"` 会被解析为 2020-02-11，因为该月最后一个有效日期是 2020-01-31，因此 42 天会被理解为该月的 31 天加上下个月的 11 天。

要检测并拒绝无效的分量值，请使用 [intl](https://pub.dev/packages/intl) 包中的 [DateFormat.parseStrict](https://pub.dev/documentation/intl/latest/intl/DateFormat/parseStrict.html)。

### tryParse

```dart
DateTime? tryParse(String formattedString)
```

根据 [formattedString] 构造一个新的 [DateTime] 实例。

与 [parse] 类似，区别在于此函数在 [parse] 会抛出 [FormatException] 的情况下返回 `null`。

## 实例属性

### day

no setter
该月中的日期，取值范围 `[1..31]`。

```dart
final moonLanding = DateTime.parse('1969-07-20 20:18:04Z');
print(moonLanding.day); // 20
```

### hour

no setter
一天中的小时数，采用 24 小时制表示，取值范围 `[0..23]`。

```dart
final moonLanding = DateTime.parse('1969-07-20 20:18:04Z');
print(moonLanding.hour); // 20
```

### isUtc

如果此 [DateTime] 被设置为 UTC 时间，则为 true。

```dart
final dDay = DateTime.utc(1944, 6, 6);
print(dDay.isUtc); // true

final local = DateTime(1944, 6, 6);
print(local.isUtc); // false
```

### microsecond

no setter
微秒数，取值范围 `[0...999]`。

```dart
final date = DateTime.parse('1970-01-01 05:01:01.234567Z');
print(date.microsecond); // 567
```

### microsecondsSinceEpoch

no setter
自"Unix 纪元"（UTC 时间 1970-01-01T00:00:00Z）以来经过的微秒数。

此值与时区无关。

此值与 Unix 纪元之间最多相差 8640000000000000000 微秒（100000000 天）。换句话说：`microsecondsSinceEpoch.abs() <= 8640000000000000000`。

注意，此值并不总能容纳进 53 位（IEEE double 的位数）。在 Web JavaScript 平台上，对于与纪元相距足够远的 DateTime 值，可能会出现舍入误差。为避免舍入误差，接近纪元的年份范围大致是 1685 到 2254。

### millisecond

no setter
毫秒数，取值范围 `[0...999]`。

```dart
final date = DateTime.parse('1970-01-01 05:01:01.234567Z');
print(date.millisecond); // 234
```

### millisecondsSinceEpoch

no setter
自"Unix 纪元"（UTC 时间 1970-01-01T00:00:00Z）以来经过的毫秒数。

此值与时区无关。

此值与 Unix 纪元之间最多相差 8640000000000000 毫秒（100000000 天）。换句话说：`millisecondsSinceEpoch.abs() <= 8640000000000000`。

### minute

no setter
分钟数，取值范围 `[0...59]`。

```dart
final moonLanding = DateTime.parse('1969-07-20 20:18:04Z');
print(moonLanding.minute); // 18
```

### month

no setter
月份，取值范围 `[1..12]`。

```dart
final moonLanding = DateTime.parse('1969-07-20 20:18:04Z');
print(moonLanding.month); // 7
assert(moonLanding.month == DateTime.july);
```

### second

no setter
秒数，取值范围 `[0...59]`。

```dart
final moonLanding = DateTime.parse('1969-07-20 20:18:04Z');
print(moonLanding.second); // 4
```

### timeZoneName

no setter
时区名称。

此值由操作系统提供，可能是缩写，也可能是完整名称。

在浏览器或类 Unix 系统上，通常返回缩写，例如 "CET" 或 "CEST"；在 Windows 上返回完整名称，例如 "Pacific Standard Time"。

### timeZoneOffset

no setter
时区偏移量，即本地时间与 UTC 之间的差值。

对于位于 UTC 以东的时区，该偏移量为正值。

注意，JavaScript、Python 和 C 返回的是 UTC 与本地时间之间的差值，而 Java、C# 和 Ruby 返回的是本地时间与 UTC 之间的差值。

例如，使用美国旧金山的本地时间：

```dart
final dateUS = DateTime.parse('2021-11-01 20:18:04Z').toLocal();
print(dateUS); // 2021-11-01 13:18:04.000
print(dateUS.timeZoneName); // PDT（太平洋夏令时）
print(dateUS.timeZoneOffset.inHours); // -7
print(dateUS.timeZoneOffset.inMinutes); // -420
```

例如，使用澳大利亚堪培拉的本地时间：

```dart
final dateAus = DateTime.parse('2021-11-01 20:18:04Z').toLocal();
print(dateAus); // 2021-11-02 07:18:04.000
print(dateAus.timeZoneName); // AEDT（澳大利亚东部夏令时）
print(dateAus.timeZoneOffset.inHours); // 11
print(dateAus.timeZoneOffset.inMinutes); // 660
```

### weekday

no setter
星期几，取值范围 [monday]（星期一）到 [sunday]（星期日）。

按照 ISO 8601 标准，一周从星期一开始，其取值为 1。

```dart
final moonLanding = DateTime.parse('1969-07-20 20:18:04Z');
print(moonLanding.weekday); // 7
assert(moonLanding.weekday == DateTime.sunday);
```

### year

no setter
年份。

```dart
final moonLanding = DateTime.parse('1969-07-20 20:18:04Z');
print(moonLanding.year); // 1969
```

## 实例方法

### add

```dart
DateTime add(Duration duration)
```

返回一个新的 [DateTime] 实例，其值为此 [DateTime] 加上 [duration] 后的结果。

```dart
final today = DateTime.now();
final fiftyDaysFromNow = today.add(const Duration(days: 50));
```

注意，实际添加的 duration 是 50 * 24 * 60 * 60 秒。如果结果 `DateTime` 的夏令时偏移量与 `this` 不同，那么结果的时刻可能与 `this` 不一致，甚至可能不是 50 天后的那个日历日期。

处理本地时间的日期时，请务必小心。

### compareTo

```dart
int compareTo(DateTime other)
```

将此 DateTime 对象与 [other] 比较，如果值相等则返回零。

[compareTo] 函数返回：

- 如果此 DateTime [isBefore] [other]，返回负值。
- 如果此 DateTime [isAtSameMomentAs] [other]，返回 `0`；
- 否则（即此 DateTime [isAfter] [other] 时）返回正值。

```dart
final now = DateTime.now();
final future = now.add(const Duration(days: 2));
final past = now.subtract(const Duration(days: 2));
final newDate = now.toUtc();

print(now.compareTo(future)); // -1
print(now.compareTo(past)); // 1
print(now.compareTo(newDate)); // 0
```

### difference

```dart
Duration difference(DateTime other)
```

返回一个 [Duration]，表示此 [DateTime] 减去 [other] 得到的差值。

如果 [other] 发生在此 [DateTime] 之后，返回的 [Duration] 将为负值。

```dart
final berlinWallFell = DateTime.utc(1989, DateTime.november, 9);
final dDay = DateTime.utc(1944, DateTime.june, 6);

final difference = berlinWallFell.difference(dDay);
print(difference.inDays); // 16592
```

差值以秒及秒的小数部分来度量。上面的差值计算的是这两个日期起始午夜之间相隔的秒数（含小数部分）。如果上面的日期使用的是本地时间而非 UTC，由于夏令时的差异，两个午夜之间的差值可能不是 24 小时的整数倍。

例如，在澳大利亚，使用本地时间而非 UTC 的类似代码：

```dart
final berlinWallFell = DateTime(1989, DateTime.november, 9);
final dDay = DateTime(1944, DateTime.june, 6);
final difference = berlinWallFell.difference(dDay);
print(difference.inDays); // 16591
assert(difference.inDays == 16592);
```

会失败，因为实际差值是 16591 天 23 小时，而 [Duration.inDays] 只返回整天数。

### isAfter

```dart
bool isAfter(DateTime other)
```

此 [DateTime] 是否发生在 [other] 之后。

此比较与时间处于 UTC 还是本地时区无关。

```dart
final now = DateTime.now();
final later = now.add(const Duration(seconds: 5));
print(later.isAfter(now)); // true
print(!now.isBefore(now)); // true

// 即使更改时区，这种关系依然保持不变。
print(later.isAfter(now.toUtc())); // true
print(later.toUtc().isAfter(now)); // true

print(!now.toUtc().isAfter(now)); // true
print(!now.isAfter(now.toUtc())); // true
```

### isAtSameMomentAs

```dart
bool isAtSameMomentAs(DateTime other)
```

此 [DateTime] 是否与 [other] 处于同一时刻。

此比较与时间处于 UTC 还是本地时区无关。

```dart
final now = DateTime.now();
final later = now.add(const Duration(seconds: 5));
print(!later.isAtSameMomentAs(now)); // true
print(now.isAtSameMomentAs(now)); // true

// 即使更改时区，这种关系依然保持不变。
print(!later.isAtSameMomentAs(now.toUtc())); // true
print(!later.toUtc().isAtSameMomentAs(now)); // true

print(now.toUtc().isAtSameMomentAs(now)); // true
print(now.isAtSameMomentAs(now.toUtc())); // true
```

### isBefore

```dart
bool isBefore(DateTime other)
```

此 [DateTime] 是否发生在 [other] 之前。

此比较与时间处于 UTC 还是本地时区无关。

```dart
final now = DateTime.now();
final earlier = now.subtract(const Duration(seconds: 5));
print(earlier.isBefore(now)); // true
print(!now.isBefore(now)); // true

// 即使更改时区，这种关系依然保持不变。
print(earlier.isBefore(now.toUtc())); // true
print(earlier.toUtc().isBefore(now)); // true

print(!now.toUtc().isBefore(now)); // true
print(!now.isBefore(now.toUtc())); // true
```

### subtract

```dart
DateTime subtract(Duration duration)
```

返回一个新的 [DateTime] 实例，其值为此 [DateTime] 减去 [duration] 后的结果。

```dart
final today = DateTime.now();
final fiftyDaysAgo = today.subtract(const Duration(days: 50));
```

注意，实际减去的 duration 是 50 * 24 * 60 * 60 秒。如果结果 `DateTime` 的夏令时偏移量与 `this` 不同，那么结果的时刻可能与 `this` 不一致，甚至可能不是 50 天前的那个日历日期。

处理本地时间的日期时，请务必小心。

### toIso8601String

```dart
String toIso8601String()
```

返回 ISO-8601 全精度扩展格式的表示形式。

UTC 时间的格式为 `yyyy-MM-ddTHH:mm:ss.mmmuuuZ`，本地/非 UTC 时间的格式为 `yyyy-MM-ddTHH:mm:ss.mmmuuu`（不带末尾的 "Z"），其中：

- `yyyy` 是年份的四位表示形式（可能为负），适用于年份在 -9999 到 9999 范围内的情况；否则是带符号的六位年份表示形式。
- `MM` 是月份，范围为 01 到 12；
- `dd` 是该月中的日期，范围为 01 到 31；
- `HH` 是小时数，范围为 00 到 23；
- `mm` 是分钟数，范围为 00 到 59；
- `ss` 是秒数，范围为 00 到 59（不含闰秒）；
- `mmm` 是毫秒数，范围为 000 到 999；
- `uuu` 是微秒数，范围为 001 到 999。如果 [microsecond] 等于 0，则省略此部分。

得到的字符串可以使用 [parse] 解析回去。

```dart
final moonLanding = DateTime.utc(1969, 7, 20, 20, 18, 04);
final isoDate = moonLanding.toIso8601String();
print(isoDate); // 1969-07-20T20:18:04.000Z
```

### toLocal

```dart
DateTime toLocal()
```

返回此 DateTime 值在本地时区下的表示。

如果此 [DateTime] 已经处于本地时区，直接返回自身；否则此方法等价于：

```dart template:expression
DateTime.fromMicrosecondsSinceEpoch(microsecondsSinceEpoch,
                                    isUtc: false)
```

### toString

```dart
String toString()
```

返回此实例的可读字符串表示形式。

返回的字符串是针对此实例所在时区构造的。`toString()` 方法只提供简单格式化的字符串，不支持国际化字符串。如需国际化，请使用 pub 共享包仓库中的 [intl](https://pub.dev/packages/intl) 包。

得到的字符串可以使用 [parse] 解析回去。

### toUtc

```dart
DateTime toUtc()
```

返回此 DateTime 值在 UTC 时区下的表示。

如果此 [DateTime] 已经处于 UTC，直接返回自身；否则此方法等价于：

```dart template:expression
DateTime.fromMicrosecondsSinceEpoch(microsecondsSinceEpoch,
                                    isUtc: true)
```

## 操作符

### ==

```dart
bool operator ==(Object other)
```

[other] 是否是一个与此对象处于同一时刻、且位于同一时区（UTC 或本地）的 [DateTime]。

```dart
final dDayUtc = DateTime.utc(1944, 6, 6);
final dDayLocal = dDayUtc.toLocal();

// 这两个日期处于同一时刻，但位于不同的时区。
assert(dDayUtc != dDayLocal);
print(dDayUtc != dDayLocal); // true
```

如需一种与时区无关、只比较时刻本身的比较方式，参见 [isAtSameMomentAs]。
