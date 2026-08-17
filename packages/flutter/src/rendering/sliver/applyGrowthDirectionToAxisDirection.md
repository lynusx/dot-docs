---
title: applyGrowthDirectionToAxisDirection
slug: applyGrowthDirectionToAxisDirection-function
---

```dart
AxisDirection applyGrowthDirectionToAxisDirection(
  AxisDirection axisDirection,
  GrowthDirection growthDirection,
)
```

如果 [GrowthDirection] 是 [GrowthDirection.reverse]，则翻转 [AxisDirection]。

具体来说，如果 `growthDirection` 是 [GrowthDirection.forward]，则返回 `axisDirection`；否则返回对 `axisDirection` 应用 [flipAxisDirection] 后的结果。

此函数适用于同时接收 [AxisDirection] 和 [GrowthDirection]、并希望计算出内容增长所沿 [AxisDirection] 的 [RenderSliver] 子类。
