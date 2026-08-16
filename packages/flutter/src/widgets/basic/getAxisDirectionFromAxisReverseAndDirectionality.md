---
title: getAxisDirectionFromAxisReverseAndDirectionality
slug: getAxisDirectionFromAxisReverseAndDirectionality-function
---

```dart
AxisDirection getAxisDirectionFromAxisReverseAndDirectionality(
  BuildContext context,
  Axis axis,
  bool reverse,
)
```

在当前 [Directionality] 下，返回给定 [Axis] 对应的 [AxisDirection]（若 `reverse` 为 true，则返回相反方向）。

若 `axis` 为 [Axis.vertical]，此函数返回 [AxisDirection.down]，除非 `reverse` 为 true，此时返回 [AxisDirection.up]。

若 `axis` 为 [Axis.horizontal]，此函数会检查当前的 [Directionality]。如果当前 [Directionality] 为从右到左，此函数返回 [AxisDirection.left]（除非 `reverse` 为 true，此时返回 [AxisDirection.right]）。类似地，如果当前 [Directionality] 为从左到右，此函数返回 [AxisDirection.right]（除非 `reverse` 为 true，此时返回 [AxisDirection.left]）。

许多滚动组件（例如 [ListView]、[GridView]、[PageView] 和 [SingleChildScrollView]）以及 [ListBody] 都使用此函数，把它们的 [Axis] 和 `reverse` 属性转换为具体的 [AxisDirection]。
