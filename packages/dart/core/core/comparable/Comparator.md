---
title: Comparator
slug: Comparator-typedef
---

```dart
typedef Comparator<T> = int Function(T a, T b)
```

通用比较函数的签名。

比较函数表示某类对象上的一种排序。类型上的全序意味着：对于任意两个值，它们要么相等，要么一个大于另一个（此时后者必然小于前者）。

[Comparator] 函数通过返回以下值来表示这样一种全序：

- 如果 [a] 小于 [b]，返回负整数；
- 如果 [a] 等于 [b]，返回零；
- 如果 [a] 大于 [b]，返回正整数。
