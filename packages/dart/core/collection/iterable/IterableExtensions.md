---
title: IterableExtensions
slug: IterableExtensions-extension
---

针对可迭代对象的操作。

## 实例属性

### firstOrNull

无 setter
此迭代器的第一个元素；若可迭代对象为空，则为 `null`。

### indexed

无 setter
此可迭代对象的索引与元素组成的元素对。

这些元素依次为 `(0, this.first)` 到 `(this.length - 1, this.last)`，按索引/迭代顺序排列。

### lastOrNull

无 setter
此可迭代对象的最后一个元素；若可迭代对象为空，则为 `null`。

此计算可能效率不高。最后一个值可能是通过迭代整个可迭代对象并临时存储每个值来找到的。该过程只迭代该可迭代对象一次。如果多次迭代不是问题，对某些可迭代对象来说，采用以下方式可能更高效：

```dart
var lastOrNull = iterable.isEmpty ? null : iterable.last;
```

### singleOrNull

无 setter
此迭代器的单个元素，或 `null`。

如果该迭代器恰好只有一个元素，则该值为该元素。否则，如果迭代器的元素个数为零个或两个及以上，则该值为 `null`。

## 实例方法

### elementAtOrNull

```dart
T? elementAtOrNull(int index)
```

此可迭代对象中位置为 [index] 的元素，或 `null`。

[index] 从零开始计数，且必须为非负数。

如果该可迭代对象至少有 `index + 1` 个元素，则返回 `elementAt(index)` 的结果，否则返回 `null`。
