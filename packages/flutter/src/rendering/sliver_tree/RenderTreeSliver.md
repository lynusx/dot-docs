---
title: RenderTreeSliver
slug: RenderTreeSliver-class
---

A sliver that places multiple [TreeSliverNode]s in a linear array along the main access, while staggering nodes that are animating into and out of view.

The extent of each child node is determined by the [itemExtentBuilder].

See also:

- [TreeSliver], the widget that creates and manages this render object.

## 构造函数

### new

```dart
RenderTreeSliver({
  required RenderSliverBoxChildManager childManager,
  required ItemExtentBuilder itemExtentBuilder,
  required Map<UniqueKey, TreeSliverNodesAnimation> activeAnimations,
  required double indentation,
})
```

Creates the render object that lays out the [TreeSliverNode]s of a [TreeSliver].

## 实例属性

### activeAnimations
no setter
The currently active [TreeSliverNode] animations.

Since the index of animating nodes can change at any time, the unique key is used to track an animation of nodes across frames.

### indentation
no setter
The number of pixels by which child nodes will be offset in the cross axis based on their [TreeSliverNodeParentData.depth].

If zero, can alternatively offset children in [TreeSliver.treeNodeBuilder] for more options to customize the indented space.

