---
title: ChildLayouter
slug: ChildLayouter-typedef
---

```dart
typedef ChildLayouter =
    Size Function(RenderBox child, BoxConstraints constraints)
```

一个函数的签名，该函数接受一个 [RenderBox]，并返回该 [RenderBox] 如果以给定 [BoxConstraints] 布局时会具有的 [Size]。

[ChildLayoutHelper.dryLayoutChild] 和 [ChildLayoutHelper.layoutChild] 均符合此签名。
