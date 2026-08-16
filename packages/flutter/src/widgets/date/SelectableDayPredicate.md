---
title: SelectableDayPredicate
slug: SelectableDayPredicate-typedef
---

```dart
typedef SelectableDayPredicate = bool Function(DateTime day)
```

用于判定日期是否可被选中的函数签名。

参见 [showDatePicker] 和 [showCupertinoModalPopup]，它们都拥有一个 [SelectableDayPredicate] 参数，用于指定日期选择器中允许选择的日期。
