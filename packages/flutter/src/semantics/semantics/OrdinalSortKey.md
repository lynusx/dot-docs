---
title: OrdinalSortKey
slug: OrdinalSortKey-class
---

A [SemanticsSortKey] that sorts based on the `double` value it is given.

The [OrdinalSortKey] compares itself with other [OrdinalSortKey]s to sort based on the order it is given.

[OrdinalSortKey]s are sorted by the optional [name], then by their [order]. If [SemanticsProperties.sortKey] is a [OrdinalSortKey], then all the other specified sort keys in the same semantics group must also be [OrdinalSortKey]s.

Keys with no [name] are compared to other keys with no [name], and will be traversed before those with a [name].

The ordinal value [order] is typically a whole number, though it can be fractional, e.g. in order to fit between two other consecutive whole numbers. The value must be finite (it cannot be [double.nan], [double.infinity], or [double.negativeInfinity]).

## 构造函数

### new

```dart
const OrdinalSortKey(double order, {String? name})
```

Creates a const semantics sort key that uses a [double] as its key value.

The [order] must be a finite number.

## 实例属性

### order
Determines the placement of this key in a sequence of keys that defines the order in which this node is traversed by the platform's accessibility services.

Lower values will be traversed first. Keys with the same [name] will be grouped together and sorted by name first, and then sorted by [order].

