---
title: TreeSliverController
slug: TreeSliverController-class
---

Enables control over the [TreeSliverNode]s of a [TreeSliver].

It can be useful to expand or collapse nodes of the tree programmatically, for example to reconfigure an existing node based on a system event. To do so, create a [TreeSliver] with a [TreeSliverController] that's owned by a stateful widget or look up the tree's automatically created [TreeSliverController] with [TreeSliverController.of]

The controller's methods to expand or collapse nodes cause the the [TreeSliver] to rebuild, so they may not be called from a build method.

## 构造函数

### new

```dart
TreeSliverController()
```

Create a controller to be used with [TreeSliver.controller].

## 静态方法

### maybeOf

```dart
TreeSliverController? maybeOf(BuildContext context)
```

Finds the [TreeSliver] from the closest instance of this class that encloses the given context and returns its [TreeSliverController].

If no [TreeSliver] encloses the given context then return null. To throw an exception instead, use [of] instead of this function.

See also:

- [of], a similar function to this one that throws if no [TreeSliver] encloses the given context. Also includes some sample code in its documentation.

### of

```dart
TreeSliverController of(BuildContext context)
```

Finds the [TreeSliverController] for the closest [TreeSliver] instance that encloses the given context.

If no [TreeSliver] encloses the given context, calling this method will cause an assert in debug mode, and throw an exception in release mode.

To return null if there is no [TreeSliver] use [maybeOf] instead.

Typical usage of the [TreeSliverController.of] function is to call it from within the `build` method of a descendant of a [TreeSliver].

When the [TreeSliver] is actually created in the same `build` function as the callback that refers to the controller, then the `context` argument to the `build` function can't be used to find the [TreeSliverController] (since it's "above" the widget being returned in the widget tree). In cases like that you can add a [Builder] widget, which provides a new scope with a [BuildContext] that is "under" the [TreeSliver].

## 实例方法

### collapseAll

```dart
void collapseAll()
```

Closes all parent [TreeSliverNode]s in the tree.

### collapseNode

```dart
void collapseNode(TreeSliverNode<Object?> node)
```

Collapses the [TreeSliverNode] that was built with this controller.

If the node is already in the collapsed state (see [isExpanded]), calling this method has no effect.

Calling this method may cause the [TreeSliver] to rebuild, so it may not be called from a build method.

Calling this method will trigger the [TreeSliver.onNodeToggle] callback.

See also:

- [expandNode], which expands the tile.
- [isExpanded] to check whether the tile is expanded.
- [TreeSliver.controller] to create a TreeSliver with a controller.

### expandAll

```dart
void expandAll()
```

Expands all parent [TreeSliverNode]s in the tree.

### expandNode

```dart
void expandNode(TreeSliverNode<Object?> node)
```

Expands the [TreeSliverNode] that was built with this controller.

If the node is already in the expanded state (see [isExpanded]), calling this method has no effect.

Calling this method may cause the [TreeSliver] to rebuild, so it may not be called from a build method.

Calling this method will trigger the [TreeSliver.onNodeToggle] callback.

See also:

- [collapseNode], which collapses the [TreeSliverNode].
- [isExpanded] to check whether the tile is expanded.
- [TreeSliver.controller] to create a TreeSliver with a controller.

### getActiveIndexFor

```dart
int? getActiveIndexFor(TreeSliverNode<Object?> node)
```

Returns the current row index of the given [TreeSliverNode].

If the node is not currently active in the tree, meaning its parent is collapsed, this will return null.

### getNodeFor

```dart
TreeSliverNode<Object?>? getNodeFor(Object? content)
```

Returns the [TreeSliverNode] containing the associated content, if it exists.

If no node exists, this will return null. This does not reflect whether or not a node [isActive], or if it is currently visible in the viewport.

### isActive

```dart
bool isActive(TreeSliverNode<Object?> node)
```

Whether or not the given [TreeSliverNode] is enclosed within its parent [TreeSliverNode].

If the [TreeSliverNode.parent] [isExpanded], or this is a root node, the given node is active and this method will return true. This does not reflect whether or not the node is visible in the [Viewport].

### isExpanded

```dart
bool isExpanded(TreeSliverNode<Object?> node)
```

Whether the given [TreeSliverNode] built with this controller is in an expanded state.

See also:

- [expandNode], which expands a given [TreeSliverNode].
- [collapseNode], which collapses a given [TreeSliverNode].
- [TreeSliver.controller] to create a TreeSliver with a controller.

### toggleNode

```dart
void toggleNode(TreeSliverNode<Object?> node)
```

Switches the given [TreeSliverNode]s expanded state.

May trigger an animation to reveal or hide the node's children based on the [TreeSliver.toggleAnimationStyle].

If the node does not have any children, nothing will happen.

