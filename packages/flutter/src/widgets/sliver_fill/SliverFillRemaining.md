---
title: SliverFillRemaining
slug: SliverFillRemaining-class
---

一种包含单个盒模型子组件的 sliver，该子组件会填满 viewport 中的剩余空间。

_要进一步了解 sliver，参见 [CustomScrollView.slivers]。_

[SliverFillRemaining] 会在交叉轴上将其 [child] 的大小设置为填满 viewport。该 sliver 及其子组件在主轴上的大小是按条件计算的，详见下文说明。

通常，这会是 viewport 中的最后一个 sliver，因为（顾名思义）该 sliver 之后不会再有任何剩余空间。

## 主轴范围

### 当 [SliverFillRemaining] 具有可滚动子组件时

[hasScrollBody] 标志指示该 sliver 的子组件是否具有可滚动主体。该值永远不为 null，默认值为 true。这种用法常见的例子是 [NestedScrollView]。在这种情况下，该 sliver 会将其子组件的大小设置为填满最大可用范围。[SliverFillRemaining] 不会约束可滚动区域，因为它可能具有无限的深度。当 [ScrollView.shrinkWrap] 为 true 时（例如某个 [ScrollView]）也是同样的情况。

### 当 [SliverFillRemaining] 不具有可滚动子组件时

当 [hasScrollBody] 设为 false 时，在考虑子组件应填充多大空间时会将子组件自身的大小纳入考量。在决定如何布局该 sliver 时，也会考虑之前的 sliver 已经滚动了多少。

如果这部分空间大于子组件的范围，并且此前已滚动的空间量没有超过 viewport 的主轴范围，那么 [SliverFillRemaining] 会将其 [child] 的大小设置为在主轴上填满 viewport。

{@tool dartpad}
在此示例中，[SliverFillRemaining] 将其 [child] 的大小设置为在两个轴上都填满 viewport 的剩余范围。图标在该 sliver 中居中显示，无论该 sliver 计算出的范围是多少，图标都会保持居中。

** See code in examples/api/lib/widgets/sliver_fill/sliver_fill_remaining.0.dart **
{@end-tool}

如果子组件的大小超过了 viewport 中的剩余空间，[SliverFillRemaining] 会转而使用其 [child] 的大小。

{@tool dartpad}
在此示例中，由于子组件的范围超过了 viewport 主轴的剩余范围，[SliverFillRemaining] 转而使用了其 [child] 的大小。

** See code in examples/api/lib/widgets/sliver_fill/sliver_fill_remaining.1.dart **
{@end-tool}

如果 [SliverConstraints.precedingScrollExtent] 超过了 viewport 主轴的长度，[SliverFillRemaining] 会转而使用其 [child] 的大小。

{@tool dartpad}
在此示例中，由于 [SliverConstraints.precedingScrollExtent] 已经超过了 viewport 主轴的范围，[SliverFillRemaining] 转而使用了其 [child] 的大小。

** See code in examples/api/lib/widgets/sliver_fill/sliver_fill_remaining.2.dart **
{@end-tool}

对于允许过量滚动的 [ScrollPhysics]（例如 [BouncingScrollPhysics]），将 [fillOverscroll] 标志设为 true 可以让 [child] 的大小*拉伸*，从而填满过量滚动的区域。无论子组件的大小是通过哪种方式确定的，都会执行此操作。

{@animation 250 500 https://flutter.github.io/assets-for-api-docs/assets/widgets/sliver_fill_remaining_fill_overscroll.mp4}

{@tool dartpad}
在此示例中，当 [fillOverscroll] 为 true 时，[SliverFillRemaining] 的子组件会拉伸以填满过量滚动的区域。该示例还包含一个固定在该 sliver 底部的按钮，无论大小或过量滚动行为如何，该按钮都不会移动。可以尝试切换 [fillOverscroll] 来查看区别。

该示例仅在支持过量滚动的设备上才能看到过量滚动行为。

** See code in examples/api/lib/widgets/sliver_fill/sliver_fill_remaining.3.dart **
{@end-tool}

另请参阅：

- [SliverFillViewport]，它会根据 viewport 的大小来设置子组件的大小，而不管滚动视图中还有什么其他内容。
- [SliverList]，它会在 viewport 中显示一组大小可变的子组件。

## 构造函数

### new

```dart
const SliverFillRemaining({
  Key? key,
  Widget? child,
  bool hasScrollBody = true,
  bool fillOverscroll = false,
})
```

创建一个填满 viewport 剩余空间的 sliver。

## 实例属性

### child

填满 viewport 剩余空间的盒模型子组件。

更多细节参见 [SliverFillRemaining] 的主体文档。

### fillOverscroll

指示子组件是否应拉伸以填满某些 scroll physics（例如 iOS 默认的 scroll physics）所产生的过量滚动区域。该标志仅在 [hasScrollBody] 为 false 时才有意义。

默认值为 false，意味着默认行为是子组件保持自身大小，不延伸进入过量滚动区域。

### hasScrollBody

指示子组件是否具有可滚动主体，该值不能为 null。

默认值为 true，此时子组件会延伸超出 viewport 并可以滚动，如 [NestedScrollView] 中所示。

将该值设为 false，会使子组件填满 viewport 的剩余部分而不再进一步延伸。但是，如果 [SliverConstraints.precedingScrollExtent] 和/或 [child] 的范围超过了 viewport 的大小，该 sliver 会转而使用子组件的大小，而不会覆盖它。
