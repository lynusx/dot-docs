---
title: ChildVicinity
slug: ChildVicinity-class
---

[TwoDimensionalViewport] 中一个子级相对于该 viewport 其他子级的相对位置。

尽管子级可以在二维空间中被任意布置，但 [ChildVicinity] 用于消除它们位置上的歧义，决定该空间中子级的遍历方式。

结合 [RenderTwoDimensionalViewport.mainAxis]，每个子级的 vicinity 决定了它在所有子级中的绘制顺序。

## 构造函数

### new

```dart
const ChildVicinity({required int xIndex, required int yIndex})
```

创建一个指向二维平面中某个子级的引用，其中 [xIndex] 和 [yIndex] 是相对于 viewport 中其他子级而言的。

## 静态属性

### invalid

表示一个未分配的子级位置。给定的子级可能正处于从一个位置移动到另一个位置的过程中。

## 实例属性

### xIndex

子级在水平轴上相对于相邻子级的索引。

尽管子级的偏移量和位置未必像表格那样严格按行和列定义，但 [ChildVicinity.xIndex] 和 [ChildVicinity.yIndex] 表示按行主序或列主序遍历的顺序。

### yIndex

子级在垂直轴上相对于相邻子级的索引。

尽管子级的偏移量和位置未必像表格那样严格按行和列定义，但 [ChildVicinity.xIndex] 和 [ChildVicinity.yIndex] 表示按行主序或列主序遍历的顺序。
