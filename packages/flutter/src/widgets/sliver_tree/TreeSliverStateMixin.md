---
title: TreeSliverStateMixin
slug: TreeSliverStateMixin-mixin
---

供实现 [TreeSliverController] 所期望的树结构的类使用的 mixin。

[TreeSliver] 使用它来实现供 [TreeSliverController] 使用的接口。

这使得 [TreeSliverController] 也可以用于其他实现了此接口的组件。

类型 [T] 与 [TreeSliver] 和 [TreeSliverNode] 的类型相关，表示 [TreeSliverNode.content] 的类型。

## 实例方法

### collapseAll

```dart
void collapseAll()
```

关闭树中所有的父级 [TreeSliverNode]。

### expandAll

```dart
void expandAll()
```

展开树中所有的父级 [TreeSliverNode]。

### getActiveIndexFor

```dart
int? getActiveIndexFor(TreeSliverNode<T> node)
```

返回给定 [TreeSliverNode] 当前所在的行索引。

如果该节点当前在树中不处于活动状态（即其父节点已折叠），则返回 null。

### getNodeFor

```dart
TreeSliverNode<T>? getNodeFor(T content)
```

获取包含关联内容的 [TreeSliverNode]（如果存在）。

如果不存在这样的节点，则返回 null。这并不反映某个节点是否 [isActive]，也不反映它是否在视口中可见。

### isActive

```dart
bool isActive(TreeSliverNode<T> node)
```

返回给定的 [TreeSliverNode] 是否被包含在其父级 [TreeSliverNode] 中。

如果 [TreeSliverNode.parent] 处于 [isExpanded] 状态（且其所有父节点也都处于展开状态），或者该节点本身是根节点，则给定节点处于活动状态，此方法返回 true。这并不反映该节点是否在 [Viewport] 中可见。

### isExpanded

```dart
bool isExpanded(TreeSliverNode<T> node)
```

返回给定的 [TreeSliverNode] 是否处于展开状态。

### toggleNode

```dart
void toggleNode(TreeSliverNode<T> node)
```

切换给定 [TreeSliverNode] 的展开状态。

可能会根据 [TreeSliver.toggleAnimationStyle] 触发动画以显示或隐藏该节点的子节点。

如果该节点没有任何子节点，则不会发生任何变化。
