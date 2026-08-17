---
title: SliverPaintOrder
slug: SliverPaintOrder-enum
---

指定 [Viewport] 内各 Sliver 的绘制顺序。

[ScrollView] 的各个 Sliver 是 [ScrollView.buildSlivers] 返回的列表。对于 [CustomScrollView]，此列表与 [CustomScrollView.slivers] 相同。对于 [ScrollView] 的其他内置子类，列表中只有一个 Sliver，此排序不产生任何效果。

无论 Sliver 按何种顺序绘制，它们都会按相反的顺序进行命中测试。

也可以将其理解为 z 方向上的排序：最后绘制（最先命中测试）的 Sliver 处于最上层，因为如果发生重叠，它会覆盖其他 Sliver。类似地，最先绘制（最后命中测试）的 Sliver 处于最下层。

## 枚举值

### firstIsTop

第一个 Sliver 绘制在最上层，最后一个 Sliver 绘制在最下层。

各 Sliver 按 [Viewport.slivers]（例如 [ScrollView.buildSlivers] 或 [CustomScrollView.slivers]）的逆序绘制，并按与 [Viewport.slivers] 相同的顺序进行命中测试。

这是默认顺序。

### lastIsTop

最后一个 Sliver 绘制在最上层，第一个 Sliver 绘制在最下层。

各 Sliver 按与 [Viewport.slivers]（例如与 [ScrollView.buildSlivers] 或 [CustomScrollView.slivers] 相同）相同的顺序绘制，并按逆序进行命中测试。
