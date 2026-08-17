---
title: debugCheckHasBoundedAxis
slug: debugCheckHasBoundedAxis-function
---

```dart
bool debugCheckHasBoundedAxis(Axis axis, BoxConstraints constraints)
```

如果给定的 [Axis] 在给定的 [BoxConstraints] 中，其主轴和交叉轴均是有界的，则返回 true；否则抛出异常。

视口（viewport）在 `performLayout` 和 `computeDryLayout` 期间会使用此函数，因为布局其子组件时需要有界约束。
