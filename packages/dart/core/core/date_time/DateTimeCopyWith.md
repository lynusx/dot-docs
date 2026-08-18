---
title: DateTimeCopyWith
slug: DateTimeCopyWith-extension
---

为 [DateTime] 对象添加 [copyWith] 方法。

## 实例方法

### copyWith

```dart
DateTime copyWith({
  int? year,
  int? month,
  int? day,
  int? hour,
  int? minute,
  int? second,
  int? millisecond,
  int? microsecond,
  bool? isUtc,
})
```

通过更新各个属性，基于当前对象创建一个新的 [DateTime]。

[copyWith] 方法创建一个新的 [DateTime] 对象，其 [DateTime.year]、[DateTime.hour] 等属性的值由同名实参提供；如果未提供实参，或实参为 `null`，则使用该属性的现有值。

示例：

```dart
final now = DateTime.now();
final sameTimeOnMoonLandingDay =
    now.copyWith(year: 1969, month: 07, day: 20);
```

与用于创建新值的 [DateTime] 和 [DateTime.utc] 构造函数一样，属性值允许超出或低于其取值范围（例如 [month] 超出 1 到 12 的范围），这会影响更高位的属性（例如，月份为 13 会导致结果变为下一年的 1 月）。

另外需要注意，如果结果是本地时间的 DateTime，季节性时区调整（夏令时）可能导致某些日期、小时和分钟的组合不存在，或者存在多次。前一种情况下，会改用相邻两个时区之一对应的时间代替；后一种情况下，会从两个可选值中选择其中一个。
