---
title: TreeSliverController
slug: TreeSliverController-class
---

允许控制 [TreeSliver] 的 [TreeSliverNode]。

以编程方式展开或折叠树的节点会很有用，例如根据系统事件重新配置现有节点。为此，可以创建一个 [TreeSliver]，并为其指定由有状态组件（`StatefulWidget`）持有的 [TreeSliverController]，或者用 [TreeSliverController.of] 查找树自动创建的 [TreeSliverController]。

控制器中用于展开或折叠节点的方法会导致 [TreeSliver] 重建，因此不能在 build 方法中调用。

## 构造函数

### new

```dart
TreeSliverController()
```

创建一个供 [TreeSliver.controller] 使用的控制器。

## 静态方法

### maybeOf

```dart
TreeSliverController? maybeOf(BuildContext context)
```

从包含给定 context 的最近一个此类实例中查找 [TreeSliver]，并返回其 [TreeSliverController]。

如果没有 [TreeSliver] 包含给定的 context，则返回 null。如果希望在找不到时抛出异常，请改用 [of]。

另请参阅：

- [of]，与此函数类似，但在没有 [TreeSliver] 包含给定 context 时会抛出异常。其文档中还包含一些示例代码。

### of

```dart
TreeSliverController of(BuildContext context)
```

查找包含给定 context 的最近一个 [TreeSliver] 实例对应的 [TreeSliverController]。

如果没有 [TreeSliver] 包含给定的 context，调用此方法会在调试模式下触发断言，并在发布模式下抛出异常。

如果希望在没有 [TreeSliver] 时返回 null，请改用 [maybeOf]。

[TreeSliverController.of] 函数的典型用法是在 [TreeSliver] 的后代组件的 `build` 方法内调用它。

当 [TreeSliver] 实际是在与引用该控制器的回调相同的 `build` 函数中创建时，该 `build` 函数的 `context` 参数无法用来查找 [TreeSliverController]（因为它在组件树中位于返回组件的"上方"）。在这种情况下，可以添加一个 [Builder] 组件，它会提供一个新的作用域，其 [BuildContext] 位于 [TreeSliver] 的"下方"。

## 实例方法

### collapseAll

```dart
void collapseAll()
```

关闭树中所有的父级 [TreeSliverNode]。

### collapseNode

```dart
void collapseNode(TreeSliverNode<Object?> node)
```

折叠使用此控制器构建的 [TreeSliverNode]。

如果该节点已处于折叠状态（参见 [isExpanded]），调用此方法不会产生任何效果。

调用此方法可能导致 [TreeSliver] 重建，因此不能在 build 方法中调用。

调用此方法会触发 [TreeSliver.onNodeToggle] 回调。

另请参阅：

- [expandNode]，用于展开该图块。
- [isExpanded]，用于检查该图块是否已展开。
- [TreeSliver.controller]，用于创建带控制器的 TreeSliver。

### expandAll

```dart
void expandAll()
```

展开树中所有的父级 [TreeSliverNode]。

### expandNode

```dart
void expandNode(TreeSliverNode<Object?> node)
```

展开使用此控制器构建的 [TreeSliverNode]。

如果该节点已处于展开状态（参见 [isExpanded]），调用此方法不会产生任何效果。

调用此方法可能导致 [TreeSliver] 重建，因此不能在 build 方法中调用。

调用此方法会触发 [TreeSliver.onNodeToggle] 回调。

另请参阅：

- [collapseNode]，用于折叠该 [TreeSliverNode]。
- [isExpanded]，用于检查该图块是否已展开。
- [TreeSliver.controller]，用于创建带控制器的 TreeSliver。

### getActiveIndexFor

```dart
int? getActiveIndexFor(TreeSliverNode<Object?> node)
```

返回给定 [TreeSliverNode] 当前所在的行索引。

如果该节点当前在树中不处于活动状态（即其父节点已折叠），则返回 null。

### getNodeFor

```dart
TreeSliverNode<Object?>? getNodeFor(Object? content)
```

返回包含关联内容的 [TreeSliverNode]（如果存在）。

如果不存在这样的节点，则返回 null。这并不反映某个节点是否 [isActive]，也不反映它当前是否在视口中可见。

### isActive

```dart
bool isActive(TreeSliverNode<Object?> node)
```

给定的 [TreeSliverNode] 是否被包含在其父级 [TreeSliverNode] 中。

如果 [TreeSliverNode.parent] 处于 [isExpanded] 状态，或者该节点本身是根节点，则给定节点处于活动状态，此方法返回 true。这并不反映该节点是否在 [Viewport] 中可见。

### isExpanded

```dart
bool isExpanded(TreeSliverNode<Object?> node)
```

使用此控制器构建的给定 [TreeSliverNode] 是否处于展开状态。

另请参阅：

- [expandNode]，用于展开给定的 [TreeSliverNode]。
- [collapseNode]，用于折叠给定的 [TreeSliverNode]。
- [TreeSliver.controller]，用于创建带控制器的 TreeSliver。

### toggleNode

```dart
void toggleNode(TreeSliverNode<Object?> node)
```

切换给定 [TreeSliverNode] 的展开状态。

可能会根据 [TreeSliver.toggleAnimationStyle] 触发动画以显示或隐藏该节点的子节点。

如果该节点没有任何子节点，则不会发生任何变化。
