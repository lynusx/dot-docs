---
title: TreeSliverIndentationType
slug: TreeSliverIndentationType-class
---

The style of indentation for [TreeSliverNode]s in a [TreeSliver], as handled by [RenderTreeSliver].

{@template flutter.rendering.TreeSliverIndentationType}
By default, the indentation is handled by [RenderTreeSliver]. Child nodes are offset by the indentation specified by [TreeSliverIndentationType.value] in the cross axis of the viewport. This means the space allotted to the indentation will not be part of the space made available to the Widget returned by [TreeSliver.treeNodeBuilder].

Alternatively, the indentation can be implemented in [TreeSliver.treeNodeBuilder], with the depth of the given tree row accessed by [TreeSliverNode.depth]. This allows for more customization in building tree rows, such as filling the indented area with decorations or ink effects.

{@tool dartpad}
This example shows a highly customized [TreeSliver] configured to [TreeSliverIndentationType.none]. This allows the indentation to be handled by the developer in [TreeSliver.treeNodeBuilder], where a decoration is used to fill the indented space.

** See code in examples/api/lib/widgets/sliver/sliver_tree.1.dart **
{@end-tool}

{@endtemplate}

## 静态属性

### none
Configures no offsetting of child nodes in a [TreeSliver].

Useful if the indentation is implemented in the [TreeSliver.treeNodeBuilder] instead for more customization options.

Child nodes will not be offset in the tree.

### standard
The default indentation of child [TreeSliverNode]s in a [TreeSliver].

Child nodes will be offset by 10 pixels for each level in the tree.

## 静态方法

### custom

```dart
TreeSliverIndentationType custom(double value)
```

Configures a custom offset for indenting child nodes in a [TreeSliver].

Child nodes will be offset by the provided number of pixels in the tree. The [value] must be a non negative number.

## 实例属性

### value
no setter
The number of pixels by which [TreeSliverNode]s will be offset according to their [TreeSliverNode.depth].

