---
title: RenderSliverList
slug: RenderSliverList-class
---

沿主轴方向将多个盒子子级排列成线性数组的 sliver。

每个子级在交叉轴方向上被强制设为 [SliverConstraints.crossAxisExtent]，但会自行决定其主轴方向上的范围。

[RenderSliverList] 通过"航位推算"（dead reckoning）来确定其滚动偏移量，因为位于该 sliver 可见部分之外的子级不会被具体化，这意味着 [RenderSliverList] 无法获知它们在主轴方向上的范围。因此，新具体化的子级会被放置在已有子级的相邻位置。如果这种航位推算导致逻辑不一致（例如试图将第 0 个子级放置在非零的滚动偏移量处），[RenderSliverList] 会生成一个 [SliverGeometry.scrollOffsetCorrection] 来恢复一致性。

如果子级在主轴方向上的范围是固定的，可以考虑使用 [RenderSliverFixedExtentList] 而不是 [RenderSliverList]，因为 [RenderSliverFixedExtentList] 不需要对其子级执行布局就能获知它们在主轴方向上的范围，因此效率更高。

另请参阅：

- [RenderSliverFixedExtentList]，对于主轴方向范围相同的子级效率更高。
- [RenderSliverGrid]，将其子级放置在任意位置。

## 构造函数

### new

```dart
RenderSliverList({required RenderSliverBoxChildManager childManager})
```

创建一个沿主轴方向将多个盒子子级排列成线性数组的 sliver。
