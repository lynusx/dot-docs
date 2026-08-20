---
title: DateTimeRange
slug: DateTimeRange-class
---

Encapsulates a start and end [DateTime] that represent the range of dates.

The range includes the [start] and [end] dates. The [start] and [end] dates may be equal to indicate a date range of a single day. The [start] date must not be after the [end] date.

See also:

- [showDateRangePicker], which displays a dialog that allows the user to select a date range.

## 构造函数

### new

```dart
DateTimeRange({required T start, required T end})
```

Creates a date range for the given start and end [DateTime].

## 实例属性

### duration

no setter
Returns a [Duration] of the time between [start] and [end].

See [DateTime.difference] for more details.

### end

The end of the range of dates.

### start

The start of the range of dates.
