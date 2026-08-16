---
title: PinnedHeaderSliver
slug: PinnedHeaderSliver-class
---

一种 sliver，使其 Widget 子组件始终保持在 [CustomScrollView] 的顶部。

对于这种相对狭窄的使用场景，此 sliver 比通用的 [SliverPersistentHeader] 更为合适，因为它不需要创建 [SliverPersistentHeaderDelegate]，也不需要预测头部（header）的大小。

{@tool dartpad}
本示例演示了此 sliver 的大小是可以变化的。按下浮动操作按钮（floating action button）会将头部的一行文本替换为两行。

** See code in examples/api/lib/widgets/sliver/pinned_header_sliver.0.dart **
{@end-tool}

{@tool dartpad}
一个更为复杂的示例，创建了一个与 iOS 设置（Settings）应用中出现的应用栏类似的效果。在此示例中，固定头部（pinned header）一开始是透明的，列表中的第一项用作应用的“Settings”标题。当该标题项完全滚动到固定头部之后时，头部会将其不透明度从 0 动画过渡到 1，并显示出（居中的）“Settings”标题。由于头部的不透明度取决于标题项的高度——而这个高度在列表完成布局之前是未知的——因此需要通过一个滚动 [NotificationListener] 来监控标题项的 [SliverGeometry.scrollExtent] 以及头部的 [SliverConstraints.scrollOffset]。更多细节参见源代码。

** See code in examples/api/lib/widgets/sliver/pinned_header_sliver.1.dart **
{@end-tool}

另请参阅：

- [SliverResizingHeader]——同样会将头部固定在 [CustomScrollView] 的顶部，但会随滚动在其最小和最大范围限制之间调整头部大小。
- [SliverFloatingHeader]——会根据向下和向上滚动，为头部添加进入和退出视图的动画。
- [SliverPersistentHeader]——一种通用头部，可配置为固定（pinned）、可调整大小（resizing）或浮动（floating）头部。

## 构造函数

### new

```dart
const PinnedHeaderSliver({Key? key, Widget? child})
```

创建一个 sliver，使其 [Widget] 子组件出现在 [CustomScrollView] 的顶部。

## 实例属性

### child

组件树中位于该组件之下的组件。

{@macro flutter.widgets.ProxyWidget.child}
