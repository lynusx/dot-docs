---
title: SemanticsSortKey
slug: SemanticsSortKey-class
---

Base class for all sort keys for [SemanticsProperties.sortKey] accessibility traversal order sorting.

Sort keys are sorted by [name], then by the comparison that the subclass implements. If [SemanticsProperties.sortKey] is specified, sort keys within the same semantic group must all be of the same type.

Keys with no [name] are compared to other keys with no [name], and will be traversed before those with a [name].

If no sort key is applied to a semantics node, then it will be ordered using a platform dependent default algorithm.

See also:

- [OrdinalSortKey] for a sort key that sorts using an ordinal.

## 构造函数

### new

```dart
const SemanticsSortKey({String? name})
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例属性

### name
An optional name that will group this sort key with other sort keys of the same [name].

Sort keys must have the same `runtimeType` when compared.

Keys with no [name] are compared to other keys with no [name], and will be traversed before those with a [name].

## 实例方法

### doCompare

```dart
int doCompare(covariant SemanticsSortKey other)
```

The implementation of [compareTo].

The argument is guaranteed to be of the same type as this object and have the same [name].

The method should return a negative number if this object comes earlier in the sort order than the argument; and a positive number if it comes later in the sort order. Returning zero causes the system to use default sort order.

