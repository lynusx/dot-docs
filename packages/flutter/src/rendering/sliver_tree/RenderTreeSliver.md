---
title: RenderTreeSliver
slug: RenderTreeSliver-class
---

沿主轴方向将多个 [TreeSliverNode] 排列成线性数组的 sliver，同时对正在动画进入或移出视图的节点进行错位处理。

每个子节点的范围由 [itemExtentBuilder] 决定。

另请参阅：

- [TreeSliver]，创建并管理此渲染对象的组件。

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

创建为 [TreeSliver] 的 [TreeSliverNode] 布局的渲染对象。

## 实例属性

### activeAnimations

no setter
当前活跃的 [TreeSliverNode] 动画。

由于正在执行动画的节点索引可能随时变化，这里使用唯一键（unique key）来跨帧追踪节点的动画。

### indentation

no setter
子节点根据其 [TreeSliverNodeParentData.depth] 在交叉轴方向上偏移的像素数。

如果为零，也可以改在 [TreeSliver.treeNodeBuilder] 中偏移子级，以获得更多自定义缩进空间的选项。
