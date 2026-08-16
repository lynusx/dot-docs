---
title: SliverOverlapAbsorberHandle
slug: SliverOverlapAbsorberHandle-class
---

提供给 [SliverOverlapAbsorber]、[SliverOverlapInjector] 和 [NestedScrollViewViewport] 的 handle，用于在 [NestedScrollView] 中转移重叠量。

同一个 [SliverOverlapAbsorberHandle] 在同一时刻只能分配给一个 [SliverOverlapAbsorber]。它也可以（通常也确实会）被分配给一个或多个 [SliverOverlapInjector]，这些 injector 必须是与该 [SliverOverlapAbsorber] 所属的同一个 [NestedScrollViewViewport] 中位置更靠后的后代节点。[SliverOverlapAbsorber] 必须是 [NestedScrollViewViewport] 的直接后代，参与同一个 sliver 布局过程。（[SliverOverlapInjector] 则可以是参与嵌套滚动视图 sliver 布局的任意后代节点。）

每当 [NestedScrollViewViewport] 被标记为需要重新布局时，都会使其所分配的 [SliverOverlapAbsorberHandle] 发出通知。此时，各 [SliverOverlapInjector]（以及其他任何使用者）有责任将自身标记为需要重新构建，以应对几何信息在后续布局过程中可能发生的变化。

另请参阅：

- [NestedScrollView]：使用 [NestedScrollViewViewport] 和 [SliverOverlapAbsorber] 来对齐其子级，其文档中展示了该类的使用示例。

## 构造函数

### new

```dart
SliverOverlapAbsorberHandle()
```

创建一个 [SliverOverlapAbsorberHandle]。

## 实例属性

### layoutExtent

无 setter
[SliverOverlapAbsorber] 当前吸收的重叠量。

它对应于 [SliverOverlapAbsorber] 子级的 [SliverGeometry.layoutExtent]。

该值会在 [SliverOverlapAbsorber] 的布局过程中更新，在其他任何时候都不应发生变化。该值变化时不会发出通知；各使用方（例如 [SliverOverlapInjector]）需要在该对象发出通知时自行将自己标记为需要重新构建，因为在那次布局过程中 [SliverOverlapAbsorber] 随后可能会改变该值。

### scrollExtent

无 setter
[SliverOverlapAbsorber] 所吸收间隙的总滚动范围。

它对应于 [SliverOverlapAbsorber] 子级的 [SliverGeometry.scrollExtent]。

该值会在 [SliverOverlapAbsorber] 的布局过程中更新，在其他任何时候都不应发生变化。该值变化时不会发出通知；各使用方（例如 [SliverOverlapInjector]）需要在该对象发出通知时自行将自己标记为需要重新构建，因为在那次布局过程中 [SliverOverlapAbsorber] 随后可能会改变该值。
