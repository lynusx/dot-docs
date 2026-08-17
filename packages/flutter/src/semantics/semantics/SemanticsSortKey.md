---
title: SemanticsSortKey
slug: SemanticsSortKey-class
---

[SemanticsProperties.sortKey] 无障碍遍历顺序排序中所有排序键的基类。

排序键先按 [name] 排序，再按子类实现的比较方式排序。如果指定了 [SemanticsProperties.sortKey]，则同一语义分组内的排序键必须是同一类型。

没有 [name] 的键只会与其他没有 [name] 的键相比较，且会先于带有 [name] 的键被遍历。

如果某个语义节点没有应用排序键，则会使用与平台相关的默认算法对其排序。

另请参阅：

- [OrdinalSortKey]，一种使用序数进行排序的排序键。

## 构造函数

### new

```dart
const SemanticsSortKey({String? name})
```

抽象的常量构造函数。此构造函数使子类能够提供常量构造函数，从而可以在常量表达式中使用。

## 实例属性

### name

一个可选的名称，会将此排序键与具有相同 [name] 的其他排序键分为一组。

比较时，排序键必须具有相同的 `runtimeType`。

没有 [name] 的键只会与其他没有 [name] 的键相比较，且会先于带有 [name] 的键被遍历。

## 实例方法

### doCompare

```dart
int doCompare(covariant SemanticsSortKey other)
```

[compareTo] 的实现。

该参数保证与此对象类型相同，且具有相同的 [name]。

如果此对象在排序顺序中排在参数之前，该方法应返回一个负数；如果排在参数之后，则应返回一个正数。返回零会导致系统使用默认排序顺序。
