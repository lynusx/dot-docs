---
title: RenderSliverFixedExtentBoxAdaptor
slug: RenderSliverFixedExtentBoxAdaptor-class
---

一个包含多个盒子子组件的 Sliver，这些子组件在主轴方向上具有显式的范围（extent）。

[RenderSliverFixedExtentBoxAdaptor] 沿主轴方向以线性数组的形式排列其子组件。每个子组件在主轴方向上都被强制设置为：当 [itemExtentBuilder] 非 null 时使用 [itemExtentBuilder] 的返回值，当 [itemExtentBuilder] 为 null 时使用 [itemExtent]；在交叉轴方向上则被强制设置为 [SliverConstraints.crossAxisExtent]。

子类应重写 [itemExtent] 或 [itemExtentBuilder] 来控制子组件在主轴方向上的尺寸。关于具有可配置 [itemExtent] 的具体子类，请参阅 [RenderSliverFixedExtentList] 或 [RenderSliverVariedExtentList]。

[RenderSliverFixedExtentBoxAdaptor] 比 [RenderSliverList] 更高效，因为 [RenderSliverFixedExtentBoxAdaptor] 无需对其子组件执行布局即可获得它们在主轴方向上的范围。

另请参阅：

- [RenderSliverFixedExtentList]，具有可配置的 [itemExtent]。
- [RenderSliverFillViewport]，根据 [SliverConstraints.viewportMainAxisExtent] 确定 [itemExtent]。
- [RenderSliverFillRemaining]，根据 [SliverConstraints.remainingPaintExtent] 确定 [itemExtent]。
- [RenderSliverList]，不要求其子组件在主轴方向上具有相同的范围。

## 构造函数

### new

```dart
RenderSliverFixedExtentBoxAdaptor({
  required RenderSliverBoxChildManager childManager,
})
```

创建一个包含多个盒子子组件的 Sliver，这些子组件在主轴方向上具有相同的范围。

## 实例属性

### itemExtent

无设置器（setter）
每个条目在主轴方向上的范围。

如果此值非 null，则 [itemExtentBuilder] 必须为 null。如果此值为 null，则 [itemExtentBuilder] 必须非 null。

### itemExtentBuilder

无设置器（setter）
每个条目在主轴方向上的范围构建器。

如果此值非 null，则 [itemExtent] 必须为 null。如果此值为 null，则 [itemExtent] 必须非 null。

### layoutDimensions

无设置器（setter）
该 Sliver 的布局尺寸。

如果该 Sliver 尚未完成布局，此值会返回一个基于当前 [constraints] 的 [SliverLayoutDimensions]。

## 实例方法

### computeMaxScrollOffset

```dart
double computeMaxScrollOffset(
  SliverConstraints constraints,
  @Deprecated(
    'The itemExtent is already available within the scope of this function. '
    'This feature was deprecated after v3.20.0-7.0.pre.',
  )
  double itemExtent,
)
```

调用此方法可获得此对象总可滚动范围的精确度量值。

必须返回从可能的最早索引的子组件起始位置到可能的最后索引的子组件结束位置之间的精确总距离。

当没有子组件可用于对应当前滚动偏移量的索引时，会使用此方法来确定该 Sliver 的精确尺寸。它必须返回一个精确的值。如果 [childManager] 为正索引返回无限数量的子组件，则不会调用此方法。

如果 [itemExtentBuilder] 为 null，则将 [itemExtent] 乘以 [RenderSliverBoxChildManager.childCount] 报告的子组件数量。如果 [itemExtentBuilder] 非 null，则对前 [RenderSliverBoxChildManager.childCount] 个子组件的范围求和。

另请参阅：

- [estimateMaxScrollOffset]，与此方法类似，但可能提供不准确的值。

### estimateMaxScrollOffset

```dart
double estimateMaxScrollOffset(
  SliverConstraints constraints, {
  int? firstIndex,
  int? lastIndex,
  double? leadingScrollOffset,
  double? trailingScrollOffset,
})
```

调用此方法可估算此对象的总可滚动范围。

必须返回从可能的最早索引的子组件起始位置到可能的最后索引的子组件结束位置之间的总距离。

默认情况下，委托给 [RenderSliverBoxChildManager.estimateMaxScrollOffset]。

另请参阅：

- [computeMaxScrollOffset]，与此方法类似，但必须提供精确的值。

### getMaxChildIndexForScrollOffset

```dart
int getMaxChildIndexForScrollOffset(
  double scrollOffset,
  @Deprecated(
    'The itemExtent is already available within the scope of this function. '
    'This feature was deprecated after v3.20.0-7.0.pre.',
  )
  double itemExtent,
)
```

在给定滚动偏移量下可见的最大子组件索引。

此函数使用 [itemExtentBuilder] 的返回值或 [itemExtent]，以避免在布局期间重复计算条目尺寸。

默认情况下，返回的值与子组件从布局偏移量零开始、按顺序、无间隙排列的结果保持一致。

### getMinChildIndexForScrollOffset

```dart
int getMinChildIndexForScrollOffset(
  double scrollOffset,
  @Deprecated(
    'The itemExtent is already available within the scope of this function. '
    'This feature was deprecated after v3.20.0-7.0.pre.',
  )
  double itemExtent,
)
```

在给定滚动偏移量下可见的最小子组件索引。

此函数使用 [itemExtentBuilder] 的返回值或 [itemExtent]，以避免在布局期间重复计算条目尺寸。

默认情况下，返回的值与子组件从布局偏移量零开始、按顺序、无间隙排列的结果保持一致。

### indexToLayoutOffset

```dart
double indexToLayoutOffset(
  @Deprecated(
    'The itemExtent is already available within the scope of this function. '
    'This feature was deprecated after v3.20.0-7.0.pre.',
  )
  double itemExtent,
  int index,
)
```

具有给定索引的子组件的布局偏移量。

此函数使用 [itemExtentBuilder] 的返回值或 [itemExtent]，以避免在布局期间重复计算条目尺寸。

默认情况下，将子组件从布局偏移量零开始、按顺序、无间隙地排列。
