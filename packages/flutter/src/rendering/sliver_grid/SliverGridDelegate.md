---
title: SliverGridDelegate
slug: SliverGridDelegate-class
---

控制网格中瓦片（tile）的布局。

给定网格当前的约束，[SliverGridDelegate] 会计算网格中瓦片的布局。瓦片可以被放置在任意位置，但由于网格会具体化一段连续的子级序列，大致按滚动偏移量顺序放置瓦片会更高效。

{@tool dartpad}
此示例展示了 [SliverGridDelegate] 如何在 [getLayout] 中根据提供的 [SliverConstraints] 返回一个配置好的 [SliverGridLayout]。

** See code in examples/api/lib/widgets/scroll_view/grid_view.0.dart **
{@end-tool}

另请参阅：

- [SliverGridDelegateWithFixedCrossAxisCount]，创建交叉轴上瓦片数量固定的布局。
- [SliverGridDelegateWithMaxCrossAxisExtent]，创建瓦片有最大交叉轴范围限制的布局。
- [GridView]，使用此委托控制其瓦片的布局。
- [SliverGrid]，使用此委托控制其瓦片的布局。
- [RenderSliverGrid]，使用此委托控制其瓦片的布局。

## 构造函数

### new

```dart
const SliverGridDelegate()
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可在 const 表达式中使用。

## 实例方法

### getLayout

```dart
SliverGridLayout getLayout(SliverConstraints constraints)
```

返回网格中瓦片尺寸和位置的相关信息。

### shouldRelayout

```dart
bool shouldRelayout(covariant SliverGridDelegate oldDelegate)
```

重写此方法，在子级需要重新布局时返回 true。

此方法应比较当前委托与给定 `oldDelegate` 的字段，如果这些字段会导致布局不同，则返回 true。
