---
title: TreeSliverRowExtentBuilder
slug: TreeSliverRowExtentBuilder-typedef
---

```dart
typedef TreeSliverRowExtentBuilder =
    double Function(
      TreeSliverNode<Object?> node,
      SliverLayoutDimensions dimensions,
    )
```

为 [TreeSliver] 中给定的 [TreeSliverNode] 返回范围（extent）的函数签名。

由 [TreeSliver.treeRowExtentBuilder] 使用，按需为树中各行确定尺寸。所提供的 [SliverLayoutDimensions] 携带当前滚动状态和 [Viewport] 尺寸的信息。

另请参阅：

- [SliverVariedExtentList]，它在列表中使用类似的条目范围构建器来动态确定子组件尺寸。
