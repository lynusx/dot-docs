---
title: TreeSliverNodesAnimation
slug: TreeSliverNodesAnimation-typedef
---

```dart
typedef TreeSliverNodesAnimation = ({int fromIndex, int toIndex, double value})
```

表示某个父级 [TreeSliverNode] 的子项在动画进入或移出视图时的动画状态。

`fromIndex` 和 `toIndex` 用于标识跟在父项之后、正在执行动画的子项，`value` 则表示当前动画的进度状态。`toIndex` 的取值是包含在内的，即该索引处的子项也属于正在执行动画的区段。

由 [TreeSliver] 作为 [RenderTreeSliver.activeAnimations] 的一部分提供给 [RenderTreeSliver]，以便正确地为正在执行动画的子项设置偏移量。
