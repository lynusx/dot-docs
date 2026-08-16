---
title: SliverResizingHeader
slug: SliverResizingHeader-class
---

一种固定在其 [CustomScrollView] 起始位置，并会随滚动在其最小和最大范围原型的固有尺寸之间调整大小的 sliver。

该 sliver 的最小和最大尺寸由 [minExtentPrototype] 和 [maxExtentPrototype] 定义，这是一对只会被布局一次的组件。可以使用 [SizedBox] 组件来定义尺寸限制。

如果 [minExtentPrototype] 为 null，则默认最小范围为 0。如果 [maxExtentPrototype] 为 null，则默认最大范围基于子组件的固有尺寸确定。

对于这种相对狭窄的使用场景，该 sliver 比通用的 [SliverPersistentHeader] 更合适，因为不需要创建 [SliverPersistentHeaderDelegate]，也不需要预先确定头部的最小或最大尺寸。

{@tool dartpad}
本示例展示了如何利用该 sliver 的两个范围原型属性，创建一个最小和最大尺寸分别对应同一个头部组件的小、大两种配置的可调整大小头部。

** See code in examples/api/lib/widgets/sliver/sliver_resizing_header.0.dart **
{@end-tool}

另请参阅：

- [PinnedHeaderSliver] —— 只是将头部固定在 [CustomScrollView] 顶部。
- [SliverFloatingHeader] —— 会根据向下和向上滚动，以动画方式让头部进入和离开视野。
- [SliverPersistentHeader] —— 一种通用的头部，可配置为固定、可调整大小或浮动头部。

## 构造函数

### new

```dart
const SliverResizingHeader({
  Key? key,
  Widget? minExtentPrototype,
  Widget? maxExtentPrototype,
  Widget? child,
})
```

创建一个固定的头部 sliver，它会随滚动在最小和最大范围原型的固有尺寸之间调整大小。

## 实例属性

### child

该 sliver 所包含的组件。

### maxExtentPrototype

只布局一次，用于沿 [CustomScrollView.scrollDirection] 轴定义该 sliver 的最大尺寸。

如果为 null，该 sliver 的最大范围基于子组件的固有尺寸确定。

该组件永远不会被显示出来。

### minExtentPrototype

只布局一次，用于沿 [CustomScrollView.scrollDirection] 轴定义该 sliver 的最小尺寸。

如果为 null，该 sliver 的最小尺寸为 0。

该组件永远不会被显示出来。
