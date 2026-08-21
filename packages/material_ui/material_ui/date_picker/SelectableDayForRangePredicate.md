---
title: SelectableDayForRangePredicate
slug: SelectableDayForRangePredicate-typedef
---

```dart
typedef SelectableDayForRangePredicate =
    bool Function(
      DateTime day,
      DateTime? selectedStartDay,
      DateTime? selectedEndDay,
    )
```

用于在日期范围选择器中判定日期是否可选的函数签名。

[selectedStartDay] 和 [selectedEndDay] 分别是日期范围当前选中的起始日期和结束日期,可根据用户的选择,有条件地启用或禁用选择器中的每个日期。(例如:在旅舍的房间选择场景中,一旦选定起始日期,就无法在下一个不可选日期之后再选择结束日期)。

参见 [showDateRangePicker],它有一个 [SelectableDayForRangePredicate] 参数,用于指定日期范围选择器中允许选择的日期。
