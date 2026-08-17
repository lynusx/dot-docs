---
title: RenderSliverEdgeInsetsPadding
slug: RenderSliverEdgeInsetsPadding-class
---

通过在各边应用 [resolvedPadding] 来向内收缩一个 [RenderSliver]。

[RenderSliverEdgeInsetsPadding] 的子类会包裹其子级的 [SliverGeometry.layoutExtent]。传入的任何 [SliverConstraints.overlap] 都会被忽略，不会传递给子级。

{@template flutter.rendering.RenderSliverEdgeInsetsPadding}
对具有滚动效果的 sliver，在视口主轴范围上施加内边距，很可能会产生不理想的效果。例如，用 `pinned:true` 包裹一个 [SliverPersistentHeader] 会导致只有应用栏保持固定，而内边距会随之滚动消失。
{@endtemplate}

## 实例属性

### afterPadding

no setter
在滚动方向上、距离滚动偏移量 0.0 最远一侧的内边距。

只有在布局开始之后才有效，因为在布局之前，该渲染对象不知道自己将按哪个方向布局。

### beforePadding

no setter
在滚动方向上、最靠近滚动偏移量 0.0 一侧的内边距。

只有在布局开始之后才有效，因为在布局之前，该渲染对象不知道自己将按哪个方向布局。

### crossAxisPadding

no setter
交叉轴方向上的总内边距。（换句话说，对于向下增长的垂直列表，即左右内边距之和。）

只有在布局开始之后才有效，因为在布局之前，该渲染对象不知道自己将按哪个方向布局。

### mainAxisPadding

no setter
[SliverConstraints.axisDirection] 方向上的总内边距。（换句话说，对于向下增长的垂直列表，即上下内边距之和。）

只有在布局开始之后才有效，因为在布局之前，该渲染对象不知道自己将按哪个方向布局。

### resolvedPadding

no setter
在每个维度上对子级施加的内边距量。

这些偏移量以视觉边缘（左、上、右、下）表示。这些值不受 [TextDirection] 影响。

调用 [performLayout] 时不能为 null，也不能包含负值。
