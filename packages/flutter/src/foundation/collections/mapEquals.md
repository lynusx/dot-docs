---
title: mapEquals
slug: mapEquals-function
---

```dart
bool mapEquals(Map<T, U>? a, Map<T, U>? b)
```

逐元素比较两个映射是否相等。

如果两个映射都为 null，或者两者都非 null 且长度相同、并且相同的键都关联着相同的值，则返回 true；否则返回 false。

如果元素是映射、列表、集合或其他集合/复合对象，则这些元素的内容不会被逐一比较，除非其相等运算符（[Object.==]）本身就是这样实现的。要检查深度相等性，可以考虑使用 [DeepCollectionEquality] 类。

另请参阅：

- [setEquals]，对集合执行类似的操作。
- [listEquals]，对列表执行类似的操作。
