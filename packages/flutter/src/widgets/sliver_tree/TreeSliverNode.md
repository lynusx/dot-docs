---
title: TreeSliverNode
slug: TreeSliverNode-class
---

用于配置 [TreeSliver] 子项的数据结构。

[TreeSliverNode.content] 可以是任意类型 [T]，但必须与所属 [TreeSliver] 的类型一致。

[depth]、[parent] 和 [isExpanded] 这几个 getter 返回的值由 [TreeSliver] 的 state 管理。

## 构造函数

### new

```dart
TreeSliverNode(
  T content, {
  List<TreeSliverNode<T>>? children,
  bool expanded = false,
})
```

为在 [TreeSliver] 中使用而创建一个 [TreeSliverNode] 实例。

## 实例属性

### children

无 setter
以此节点为 [parent] 的其他 [TreeSliverNode]。

修改 [TreeSliver] 中节点的子节点会导致树重建，以便将新增加的活动节点反映到树中。

### content

无 setter
该节点的主体内容。

必须与 [TreeSliver] 的类型一致。

### depth

无 setter
该节点与树的根节点之间相隔的父节点数量。

### isExpanded

无 setter
该节点在树中是否处于展开状态。

如果没有子节点，则不能展开。

### parent

无 setter
该节点的父级 [TreeSliverNode]。
