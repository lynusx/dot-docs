---
title: TreeSliver
slug: TreeSliver-class
---

一个用于在可垂直和水平滚动的 [Viewport] 中显示可展开和折叠的 [TreeSliverNode] 的组件。

类型 [T] 与 [TreeSliver] 和 [TreeSliverNode] 的类型相关联，表示 [TreeSliverNode.content] 的类型。

树的各行由 [Viewport] 的渲染对象按需布局，使用的是 [TreeSliver.treeNodeBuilder]。该 builder 只会为可见节点，或位于 [Viewport.cacheExtent] 范围内的节点调用。

[TreeSliver.treeNodeBuilder] 返回代表给定 [TreeSliverNode] 的 [Widget]。

[TreeSliver.treeRowExtentBuilder] 返回一个 double 值，表示给定节点在主轴上的范围。

提供 [TreeSliverController] 后，即可查询和控制树中各节点的状态。

[TreeSliver] 仅支持垂直方向为 [AxisDirection.down]、水平方向为 [AxisDirection.right] 的轴方向。

{@tool dartpad}
本示例使用 [TreeSliver] 显示节点，并在节点被选中时高亮显示。

** See code in examples/api/lib/widgets/sliver/sliver_tree.0.dart **
{@end-tool}

{@tool dartpad}
本示例展示了一个高度自定义的 [TreeSliver]，其配置为 [TreeSliverIndentationType.none]。这使得缩进可以由开发者在 [TreeSliver.treeNodeBuilder] 中自行处理，其中使用了一个装饰效果来填充缩进空间。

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

创建一个 [TreeSliver] 实例，用于显示节点展开和折叠带有动画效果的 [TreeSliverNode]。

## 静态属性

### defaultAnimationCurve

默认值为 [Curves.linear]，用于树的节点展开和折叠动画。

### defaultAnimationDuration

默认 [Duration] 为 150 毫秒，用于树的节点展开和折叠动画。

### defaultToggleAnimationStyle

当 [toggleAnimationStyle] 未提供时，用于节点展开和折叠动画的默认 [AnimationStyle]。

## 静态方法

### defaultTreeNodeBuilder

```dart
Widget defaultTreeNodeBuilder(
  BuildContext context,
  TreeSliverNode<Object?> node,
  AnimationStyle toggleAnimationStyle,
)
```

返回给定 [TreeSliverNode] 的默认树行。

由 [TreeSliver.treeNodeBuilder] 使用。

该方法会返回一个 [Row]，其中包含 [TreeSliverNode.content] 的 [toString]。如果该 [TreeSliverNode] 是其他节点的父节点，内容前面会有一个箭头图标，点击该图标会触发展开和折叠动画。

### defaultTreeRowExtentBuilder

```dart
double defaultTreeRowExtentBuilder(
  TreeSliverNode<Object?> node,
  SliverLayoutDimensions dimensions,
)
```

返回树中各行的固定默认范围，即 40 像素。

由 [TreeSliver.treeRowExtentBuilder] 使用。

### wrapChildToToggleNode

```dart
Widget wrapChildToToggleNode({
  required TreeSliverNode<Object?> node,
  required Widget child,
})
```

用于触发 [TreeSliverNode] 展开或折叠的包装方法。

作为 [TreeSliver.defaultTreeNodeBuilder] 的一部分，用于包装父级 [TreeSliverNode] 的前导图标，使点击该图标时触发动画。

如果你要定义自己的 [TreeSliver.treeNodeBuilder]，可以使用此方法包装所返回组件的部分或全部内容，以便触发该节点的状态变化。

## 实例属性

### addAutomaticKeepAlives

{@macro flutter.widgets.SliverChildBuilderDelegate.addAutomaticKeepAlives}

### addRepaintBoundaries

{@macro flutter.widgets.SliverChildBuilderDelegate.addRepaintBoundaries}

### addSemanticIndexes

{@macro flutter.widgets.SliverChildBuilderDelegate.addSemanticIndexes}

### controller

如果提供了该 controller，就可以用它来展开和折叠 [TreeSliverNode]，或查询 [TreeSliver] 当前状态的相关信息。

### findChildIndexCallback

{@macro flutter.widgets.SliverChildBuilderDelegate.findChildIndexCallback}

### indentation

子节点根据其 [TreeSliverNode.depth] 在交叉轴上偏移的像素数。

{@macro flutter.rendering.TreeSliverIndentationType}

### onNodeToggle

当某个 [TreeSliverNode] 展开或折叠时调用。

如果某个 [TreeSliverNode] 没有任何子节点，则不会调用该回调。

### semanticIndexCallback

{@macro flutter.widgets.SliverChildBuilderDelegate.semanticIndexCallback}

### semanticIndexOffset

{@macro flutter.widgets.SliverChildBuilderDelegate.semanticIndexOffset}

### toggleAnimationStyle

[TreeSliver] 中节点展开和折叠的默认 [AnimationStyle]。

默认的 [AnimationStyle.duration] 使用 [TreeSliver.defaultAnimationDuration]，即 150 毫秒。

默认的 [AnimationStyle.curve] 使用 [TreeSliver.defaultAnimationCurve]，即 [Curves.linear]。

要禁用树的动画，可使用 [AnimationStyle.noAnimation]。

### tree

[TreeSliver] 中可能显示的 [TreeSliverNode] 列表。

除根节点外，某个给定 [TreeSliverNode] 是否显示，取决于其父节点的 [TreeSliverNode.isExpanded] 值。在按需构建节点时，[TreeSliver] 会设置 [TreeSliverNode.parent] 和 [TreeSliverNode.depth]，以确保树结构的完整性。

### treeNodeBuilder

用于为给定节点构建 [TreeSliver] 条目时调用。

默认情况下，如果未设置该属性，则使用 [TreeSliver.defaultTreeNodeBuilder]。

### treeRowExtentBuilder

用于计算给定 [TreeSliverNode] 所构建组件范围时调用。

默认情况下，如果未设置该属性，则使用 [TreeSliver.defaultTreeRowExtentBuilder]。

另请参阅：

- [SliverVariedExtentList.itemExtentBuilder]，一个非常类似的方法，允许用户按需动态计算范围。
