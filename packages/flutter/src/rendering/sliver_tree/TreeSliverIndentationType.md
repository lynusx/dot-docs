---
title: TreeSliverIndentationType
slug: TreeSliverIndentationType-class
---

[TreeSliver] 中 [TreeSliverNode] 的缩进样式，由 [RenderTreeSliver] 处理。

{@template flutter.rendering.TreeSliverIndentationType}
默认情况下，缩进由 [RenderTreeSliver] 处理。子节点会在视口的交叉轴方向上，按 [TreeSliverIndentationType.value] 指定的缩进量偏移。这意味着分配给缩进的空间不会计入 [TreeSliver.treeNodeBuilder] 返回的组件可用的空间。

另一种方式是在 [TreeSliver.treeNodeBuilder] 中实现缩进，此时可通过 [TreeSliverNode.depth] 获取给定树行的深度。这种方式在构建树行时可以有更多自定义空间，例如用装饰或水波纹效果填充缩进区域。

{@tool dartpad}
此示例展示了一个高度自定义的 [TreeSliver]，配置为 [TreeSliverIndentationType.none]。这使得开发者可以在 [TreeSliver.treeNodeBuilder] 中自行处理缩进，并用装饰填充缩进空间。

** See code in examples/api/lib/widgets/sliver/sliver_tree.1.dart **
{@end-tool}

{@endtemplate}

## 静态属性

### none

配置 [TreeSliver] 中子节点不进行任何偏移。

如果改为在 [TreeSliver.treeNodeBuilder] 中实现缩进以获得更多自定义选项，此配置会很有用。

子节点在树中不会被偏移。

### standard

[TreeSliver] 中子级 [TreeSliverNode] 的默认缩进。

子节点在树中每一层级会偏移 10 像素。

## 静态方法

### custom

```dart
TreeSliverIndentationType custom(double value)
```

为 [TreeSliver] 中子节点的缩进配置一个自定义偏移量。

子节点在树中会按提供的像素数偏移。[value] 必须是非负数。

## 实例属性

### value

no setter
[TreeSliverNode] 根据其 [TreeSliverNode.depth] 所偏移的像素数。
