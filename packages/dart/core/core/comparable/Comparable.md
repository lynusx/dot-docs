---
title: Comparable
slug: Comparable-class
---

供具有内在排序的类型使用的接口。

[compareTo] 操作定义了对象间的全序关系，可用于排序。

[Comparable] 接口应用于表示某个类型的自然排序。如果一个类型可以有多种排序方式，且没有哪一种是显而易见的自然排序，那么最好不要使用 [Comparable] 接口，而应改为提供独立的 [Comparator]。

建议 [Comparable] 的排序结果与其 [operator ==] 相等性保持一致（当且仅当 `a == b` 时 `a.compareTo(b) == 0`），但这并非强制要求。例如，[double] 和 [DateTime] 的 `compareTo` 方法就与 [operator ==] 运算符不一致：对于 double 而言，[compareTo] 方法比相等性判断更精确；对于 [DateTime] 而言则相反，精确度更低。

示例：

```dart
(0.0).compareTo(-0.0);   // => 1
0.0 == -0.0;             // => true
var now = DateTime.now();
var utcNow = now.toUtc();
now == utcNow;           // => false
now.compareTo(utcNow);   // => 0
```

[Comparable] 接口并不意味着一定存在比较运算符 `<`、`<=`、`>` 和 `>=`。只有当排序本身就是一种"小于/大于"式的排序——也就是自然会用"小于"这类词来描述两个元素顺序关系的排序——才应该定义这些运算符。

如果相等运算符与 [compareTo] 不一致，比较运算符应该以相等运算符为准，因而很可能也会与 [compareTo] 不一致。否则，比较运算符应该与 [compareTo] 方法保持一致，使得当且仅当 `a.compareTo(b) < 0` 时 `a < b` 成立。

[double] 类定义的比较运算符与相等性判断是兼容的，但这些运算符在 -0.0 和 NaN 上的表现与 [double.compareTo] 不同。

[DateTime] 类没有比较运算符，取而代之的是命名更精确的 [DateTime.isBefore] 和 [DateTime.isAfter]，二者都与 [DateTime.compareTo] 保持一致。

## 静态方法

### compare

```dart
int compare(Comparable a, Comparable b)
```

一个 [Comparator]，用于比较两个可比较对象。

返回 `a.compareTo(b)` 的结果。如果 `a` 与 `b` 的类型不可比较，此调用可能会在运行时失败。

此工具函数被用作集合排序的默认比较器，例如在 [List] 的排序函数中。

## 实例方法

### compareTo

```dart
int compareTo(T other)
```

比较此对象与另一个对象。

返回一个类似 [Comparator] 的值，用于比较 `this` 和 [other]：如果 `this` 排在 [other] 之前，返回负整数；如果 `this` 排在 [other] 之后，返回正整数；如果 `this` 和 [other] 顺序相同，返回零。

[other] 实参必须是一个可以与此对象比较的值。
