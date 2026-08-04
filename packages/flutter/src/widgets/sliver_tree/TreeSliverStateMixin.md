---
title: TreeSliverStateMixin
slug: TreeSliverStateMixin-mixin
---

A mixin for classes implementing a tree structure as expected by a [TreeSliverController].

Used by [TreeSliver] to implement an interface for the [TreeSliverController].

This allows the [TreeSliverController] to be used in other widgets that implement this interface.

The type [T] correlates to the type of [TreeSliver] and [TreeSliverNode], representing the type of [TreeSliverNode.content].

## 实例方法

### collapseAll

```dart
void collapseAll()
```

Closes all parent [TreeSliverNode]s in the tree.

### expandAll

```dart
void expandAll()
```

Expands all parent [TreeSliverNode]s in the tree.

### getActiveIndexFor

```dart
int? getActiveIndexFor(TreeSliverNode<T> node)
```

Returns the current row index of the given [TreeSliverNode].

If the node is not currently active in the tree, meaning its parent is collapsed, this will return null.

### getNodeFor

```dart
TreeSliverNode<T>? getNodeFor(T content)
```

Retrieves the [TreeSliverNode] containing the associated content, if it exists.

If no node exists, this will return null. This does not reflect whether or not a node [isActive], or if it is visible in the viewport.

### isActive

```dart
bool isActive(TreeSliverNode<T> node)
```

Returns whether or not the given [TreeSliverNode] is enclosed within its parent [TreeSliverNode].

If the [TreeSliverNode.parent] [isExpanded] (and all its parents are expanded), or this is a root node, the given node is active and this method will return true. This does not reflect whether or not the node is visible in the [Viewport].

### isExpanded

```dart
bool isExpanded(TreeSliverNode<T> node)
```

Returns whether or not the given [TreeSliverNode] is expanded.

### toggleNode

```dart
void toggleNode(TreeSliverNode<T> node)
```

Switches the given [TreeSliverNode]s expanded state.

May trigger an animation to reveal or hide the node's children based on the [TreeSliver.toggleAnimationStyle].

If the node does not have any children, nothing will happen.

