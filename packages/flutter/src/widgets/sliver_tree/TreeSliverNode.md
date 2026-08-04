---
title: TreeSliverNode
slug: TreeSliverNode-class
---

A data structure for configuring children of a [TreeSliver].

A [TreeSliverNode.content] can be of any type [T], but must correspond with the same type of the [TreeSliver].

The values returned by [depth], [parent] and [isExpanded] getters are managed by the [TreeSliver]'s state.

## 构造函数

### new

```dart
TreeSliverNode(
  T content, {
  List<TreeSliverNode<T>>? children,
  bool expanded = false,
})
```

Creates a [TreeSliverNode] instance for use in a [TreeSliver].

## 实例属性

### children
no setter
Other [TreeSliverNode]s that this node will be [parent] to.

Modifying the children of nodes in a [TreeSliver] will cause the tree to be rebuilt so that newly added active nodes are reflected in the tree.

### content
no setter
The subject matter of the node.

Must correspond with the type of [TreeSliver].

### depth
no setter
The number of parent nodes between this node and the root of the tree.

### isExpanded
no setter
Whether or not this node is expanded in the tree.

Cannot be expanded if there are no children.

### parent
no setter
The parent [TreeSliverNode] of this node.

