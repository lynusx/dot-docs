---
title: setEquals
slug: setEquals-function
---

```dart
bool setEquals(Set<T>? a, Set<T>? b)
```

逐元素比较两个集合是否相等。

如果两个集合都为 null，或者两者都非 null 且长度相同、并包含相同的成员，则返回 true；否则返回 false。顺序不参与比较。

如果元素是映射、列表、集合或其他集合/复合对象，则这些元素的内容不会被逐一比较，除非其相等运算符（[Object.==]）本身就是这样实现的。要检查深度相等性，可以考虑使用 [DeepCollectionEquality] 类。

另请参阅：

- [listEquals]，对列表执行类似的操作。
- [mapEquals]，对映射执行类似的操作。
