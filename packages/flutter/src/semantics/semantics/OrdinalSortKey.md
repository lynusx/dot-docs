---
title: OrdinalSortKey
slug: OrdinalSortKey-class
---

根据所给定的 `double` 值进行排序的 [SemanticsSortKey]。

[OrdinalSortKey] 会与其他 [OrdinalSortKey] 进行比较，按其给定的顺序值进行排序。

[OrdinalSortKey] 先按可选的 [name] 排序，再按其 [order] 排序。如果 [SemanticsProperties.sortKey] 是 [OrdinalSortKey]，则同一语义分组中其他所有指定的排序键也必须是 [OrdinalSortKey]。

没有 [name] 的键只会与其他没有 [name] 的键相比较，且会先于带有 [name] 的键被遍历。

序数值 [order] 通常是一个整数，但也可以是小数，例如为了插入两个连续整数之间。该值必须是有限的（不能是 [double.nan]、[double.infinity] 或 [double.negativeInfinity]）。

## 构造函数

### new

```dart
const OrdinalSortKey(double order, {String? name})
```

创建一个使用 [double] 作为键值的常量语义排序键。

[order] 必须是一个有限数。

## 实例属性

### order

决定该键在一系列键中的位置，这一序列定义了平台无障碍服务遍历该节点的顺序。

值越小越先被遍历。拥有相同 [name] 的键会被分到一组，先按名称排序，再按 [order] 排序。
