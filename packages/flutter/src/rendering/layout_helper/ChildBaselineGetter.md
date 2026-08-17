---
title: ChildBaselineGetter
slug: ChildBaselineGetter-typedef
---

```dart
typedef ChildBaselineGetter =
    double? Function(
      RenderBox child,
      BoxConstraints constraints,
      TextBaseline baseline,
    )
```

一个函数的签名，该函数接受一个 [RenderBox]，并返回该 [RenderBox] 如果以给定 [BoxConstraints] 布局时会具有的基线偏移量。

[ChildLayoutHelper.getDryBaseline] 和 [ChildLayoutHelper.getBaseline] 均符合此签名。
