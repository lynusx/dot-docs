---
title: applyGrowthDirectionToScrollDirection
slug: applyGrowthDirectionToScrollDirection-function
---

```dart
ScrollDirection applyGrowthDirectionToScrollDirection(
  ScrollDirection scrollDirection,
  GrowthDirection growthDirection,
)
```

如果 [GrowthDirection] 是 [GrowthDirection.reverse]，则翻转 [ScrollDirection]。

具体来说，如果 `scrollDirection` 是 [GrowthDirection.forward]，则返回 `scrollDirection`；否则返回对 `scrollDirection` 应用 [flipScrollDirection] 后的结果。

此函数适用于同时接收 [ScrollDirection] 和 [GrowthDirection]、并希望计算出内容增长所沿 [ScrollDirection] 的 [RenderSliver] 子类。
