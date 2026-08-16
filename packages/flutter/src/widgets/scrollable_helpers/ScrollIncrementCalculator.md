---
title: ScrollIncrementCalculator
slug: ScrollIncrementCalculator-typedef
---

```dart
typedef ScrollIncrementCalculator =
    double Function(ScrollIncrementDetails details)
```

一个函数的 typedef，可根据给定的 [ScrollIncrementDetails] 计算某种滚动增量所对应的偏移量。

此函数用作 [Scrollable.incrementCalculator] 的类型，会从 [ScrollAction] 中被调用。
