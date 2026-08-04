---
title: TreeSliver
slug: TreeSliver-class
---

A widget that displays [TreeSliverNode]s that expand and collapse in a vertically and horizontally scrolling [Viewport].

The type [T] correlates to the type of [TreeSliver] and [TreeSliverNode], representing the type of [TreeSliverNode.content].

The rows of the tree are laid out on demand by the [Viewport]'s render object, using [TreeSliver.treeNodeBuilder]. This will only be called for the nodes that are visible, or within the [Viewport.cacheExtent].

The [TreeSliver.treeNodeBuilder] returns the [Widget] that represents the given [TreeSliverNode].

The [TreeSliver.treeRowExtentBuilder] returns a double representing the extent of a given node in the main axis.

Providing a [TreeSliverController] will enable querying and controlling the state of nodes in the tree.

A [TreeSliver] only supports a vertical axis direction of [AxisDirection.down] and a horizontal axis direction of [AxisDirection.right].

{@tool dartpad}
This example uses a [TreeSliver] to display nodes, highlighting nodes as they are selected.

** See code in examples/api/lib/widgets/sliver/sliver_tree.0.dart **
{@end-tool}

{@tool dartpad}
This example shows a highly customized [TreeSliver] configured to [TreeSliverIndentationType.none]. This allows the indentation to be handled by the developer in [TreeSliver.treeNodeBuilder], where a decoration is used to fill the indented space.

** See code in examples/api/lib/widgets/sliver/sliver_tree.1.dart **
{@end-tool}

## 构造函数

### new

```dart
const TreeSliver({
  Key? key,
  required List<TreeSliverNode<T>> tree,
  TreeSliverNodeBuilder treeNodeBuilder = TreeSliver.defaultTreeNodeBuilder,
  TreeSliverRowExtentBuilder treeRowExtentBuilder =
      TreeSliver.defaultTreeRowExtentBuilder,
  TreeSliverController? controller,
  TreeSliverNodeCallback? onNodeToggle,
  AnimationStyle? toggleAnimationStyle,
  TreeSliverIndentationType indentation = TreeSliverIndentationType.standard,
  bool addAutomaticKeepAlives = true,
  bool addRepaintBoundaries = true,
  bool addSemanticIndexes = true,
  SemanticIndexCallback semanticIndexCallback =
      _kDefaultSemanticIndexCallback,
  int semanticIndexOffset = 0,
  int? Function(Key)? findChildIndexCallback,
})
```

Creates an instance of a [TreeSliver] for displaying [TreeSliverNode]s that animate expanding and collapsing of nodes.

## 静态属性

### defaultAnimationCurve
A default of [Curves.linear], which is used in the tree's expanding and collapsing node animation.

### defaultAnimationDuration
A default [Duration] of 150 milliseconds, which is used in the tree's expanding and collapsing node animation.

### defaultToggleAnimationStyle
The default [AnimationStyle] used for node expand and collapse animations, when one has not been provided in [toggleAnimationStyle].

## 静态方法

### defaultTreeNodeBuilder

```dart
Widget defaultTreeNodeBuilder(
  BuildContext context,
  TreeSliverNode<Object?> node,
  AnimationStyle toggleAnimationStyle,
)
```

Returns the default tree row for a given [TreeSliverNode].

Used by [TreeSliver.treeNodeBuilder].

This will return a [Row] containing the [toString] of [TreeSliverNode.content]. If the [TreeSliverNode] is a parent of additional nodes, a arrow icon will precede the content, and will trigger an expand and collapse animation when tapped.

### defaultTreeRowExtentBuilder

```dart
double defaultTreeRowExtentBuilder(
  TreeSliverNode<Object?> node,
  SliverLayoutDimensions dimensions,
)
```

Returns the fixed default extent for rows in the tree, which is 40 pixels.

Used by [TreeSliver.treeRowExtentBuilder].

### wrapChildToToggleNode

```dart
Widget wrapChildToToggleNode({
  required TreeSliverNode<Object?> node,
  required Widget child,
})
```

A wrapper method for triggering the expansion or collapse of a [TreeSliverNode].

Used as part of [TreeSliver.defaultTreeNodeBuilder] to wrap the leading icon of parent [TreeSliverNode]s such that tapping on it triggers the animation.

If defining your own [TreeSliver.treeNodeBuilder], this method can be used to wrap any part, or all, of the returned widget in order to trigger the change in state for the node.

## 实例属性

### addAutomaticKeepAlives
{@macro flutter.widgets.SliverChildBuilderDelegate.addAutomaticKeepAlives}

### addRepaintBoundaries
{@macro flutter.widgets.SliverChildBuilderDelegate.addRepaintBoundaries}

### addSemanticIndexes
{@macro flutter.widgets.SliverChildBuilderDelegate.addSemanticIndexes}

### controller
If provided, the controller can be used to expand and collapse [TreeSliverNode]s, or lookup information about the current state of the [TreeSliver].

### findChildIndexCallback
{@macro flutter.widgets.SliverChildBuilderDelegate.findChildIndexCallback}

### indentation
The number of pixels children will be offset by in the cross axis based on their [TreeSliverNode.depth].

{@macro flutter.rendering.TreeSliverIndentationType}

### onNodeToggle
Called when a [TreeSliverNode] expands or collapses.

This will not be called if a [TreeSliverNode] does not have any children.

### semanticIndexCallback
{@macro flutter.widgets.SliverChildBuilderDelegate.semanticIndexCallback}

### semanticIndexOffset
{@macro flutter.widgets.SliverChildBuilderDelegate.semanticIndexOffset}

### toggleAnimationStyle
The default [AnimationStyle] for expanding and collapsing nodes in the [TreeSliver].

The default [AnimationStyle.duration] uses [TreeSliver.defaultAnimationDuration], which is 150 milliseconds.

The default [AnimationStyle.curve] uses [TreeSliver.defaultAnimationCurve], which is [Curves.linear].

To disable the tree animation, use [AnimationStyle.noAnimation].

### tree
The list of [TreeSliverNode]s that may be displayed in the [TreeSliver].

Beyond root nodes, whether or not a given [TreeSliverNode] is displayed depends on the [TreeSliverNode.isExpanded] value of its parent. The [TreeSliver] will set the [TreeSliverNode.parent] and [TreeSliverNode.depth] as nodes are built on demand to ensure the integrity of the tree.

### treeNodeBuilder
Called to build and entry of the [TreeSliver] for the given node.

By default, if this is unset, the [TreeSliver.defaultTreeNodeBuilder] is used.

### treeRowExtentBuilder
Called to calculate the extent of the widget built for the given [TreeSliverNode].

By default, if this is unset, the [TreeSliver.defaultTreeRowExtentBuilder] is used.

See also:

- [SliverVariedExtentList.itemExtentBuilder], a very similar method that allows users to dynamically compute extents on demand.

