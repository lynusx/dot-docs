---
title: DateTimeRange
slug: DateTimeRange-class
---

封装一对起止 [DateTime]，表示日期范围。

该范围包含 [start] 和 [end] 日期。[start] 和 [end] 日期可以相等，表示单日的日期范围。[start] 日期不能晚于 [end] 日期。

另请参阅：

- [showDateRangePicker]，显示一个允许用户选择日期范围的对话框。

## 构造函数

### new

```dart
DateTimeRange({required T start, required T end})
```

根据给定的起止 [DateTime] 创建日期范围。

## 实例属性

### duration

无设置器
返回 [start] 和 [end] 之间的时间间隔 [Duration]。

更多细节请参阅 [DateTime.difference]。

### end

日期范围的结束日期。

### start

日期范围的起始日期。
