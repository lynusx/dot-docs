---
title: mergeSort
slug: mergeSort-function
---

```dart
void mergeSort(
  List<T> list, {
  int start = 0,
  int? end,
  int Function(T, T)? compare,
})
```

使用归并排序（merge sort）算法，对列表中从 `start`（含）到 `end`（不含）之间的部分进行排序。

如果省略 `compare`，则默认对这些对象调用 [Comparable.compareTo]。如果任意对象未实现 [Comparable]，则会抛出 [TypeError]（调用栈中可能将其显示为 `_CastError` 或 `_TypeError`，但捕获时应使用 [TypeError]）。

归并排序的原理是将任务拆分为两部分，分别递归排序，然后将两个已排序的部分合并。

排序 `n` 个元素大约需要 `n * log(n)` 次比较和移动操作，但需要额外的空间，大小与被排序的列表大致相同。

这种归并排序是稳定的：相等的元素在排序后仍保持其原有的相对顺序。

对于较小的列表（少于 32 个元素），[mergeSort] 会自动改用插入排序，因为插入排序对小列表更高效。该插入排序同样是稳定的。
