---
title: FocusTraversalPolicy
slug: FocusTraversalPolicy-class
---

决定在一个 [FocusTraversalGroup] 内如何遍历可聚焦组件。

焦点遍历策略决定了相对于当前获得焦点的 [FocusNode]（通常是一个 [Focus] 组件）所关联的组件而言，哪个组件是"下一个"、"上一个"，或位于某个方向上。

可以使用预定义的子类之一，也可以定义自定义策略来创建独特的焦点顺序。

在定义自己的策略时，子类应实现 [sortDescendants]，以提供期望的后代遍历顺序。

另请参阅：

- [FocusNode]：关于焦点系统的说明。
- [FocusTraversalGroup]：将组件树层级中位于其下方的 [Focus] 节点分组，并为其施加遍历策略的组件。
- [FocusNode]：受遍历策略影响的对象。
- [WidgetOrderTraversalPolicy]：依据组件创建顺序来描述遍历顺序的策略。
- [ReadingOrderTraversalPolicy]：按照当前 [Directionality] 下自然的"阅读顺序"来描述遍历顺序的策略。
- [OrderedTraversalPolicy]：通过 [FocusTraversalOrder] 组件显式描述遍历顺序的策略。
- [DirectionalFocusTraversalPolicyMixin]：实现按方向进行焦点遍历的 mixin 类。

## 构造函数

### new

```dart
const FocusTraversalPolicy({
  TraversalRequestFocusCallback? requestFocusCallback,
})
```

抽象的 const 构造函数。该构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

{@template flutter.widgets.FocusTraversalPolicy.requestFocusCallback}
`requestFocusCallback` 可用于覆盖焦点请求的默认行为。如果 `requestFocusCallback` 为空值，则默认为 [FocusTraversalPolicy.defaultTraversalRequestFocusCallback]。
{@endtemplate}

## 静态方法

### defaultTraversalRequestFocusCallback

```dart
void defaultTraversalRequestFocusCallback(
  FocusNode node, {
  ScrollPositionAlignmentPolicy? alignmentPolicy,
  double? alignment,
  Duration? duration,
  Curve? curve,
})
```

[requestFocusCallback] 的默认值。向 `node` 请求焦点，并通过调用 [Scrollable.ensureVisible] 确保该节点可见。

## 实例属性

### requestFocusCallback

使用键盘遍历焦点节点时，用于将焦点从一个节点移动到另一个节点的回调。默认情况下，它会向下一个节点请求焦点，并在该节点位于可滚动区域内时确保其可见。

## 实例方法

### changedScope

```dart
void changedScope({FocusNode? node, FocusScopeNode? oldScope})
```

每当给定的 [node] 被重新挂载到新的 scope 下时都会调用该方法，从而让策略有机会更新或使其针对该节点按 scope 维护的缓存数据失效。

[oldScope] 是该节点此前所属的旧 scope（如果有的话）。

默认实现不做任何事。

### findFirstFocus

```dart
FocusNode? findFirstFocus(
  FocusNode currentNode, {
  bool ignoreCurrentFocus = false,
})
```

返回焦点向前遍历、且当前没有焦点时应获得焦点的节点。

返回的节点是：当焦点向前遍历（即使用 [next]）、且 `currentNode` 所属的最近 [FocusScopeNode] 中当前没有焦点时，应获得焦点的节点。

如果 `ignoreCurrentFocus` 为 false 或未提供，该函数会返回 `currentNode` 最近 scope 上的 [FocusScopeNode.focusedChild]（如果已设置），否则返回 [sortDescendants] 中的第一个节点，如果没有后代节点则返回给定的 `currentNode`。

如果 `ignoreCurrentFocus` 为 true，则该算法返回 [sortDescendants] 中的第一个节点，如果没有后代节点则返回给定的 `currentNode`。

另请参阅：

- [next]：用于将焦点移动到下一个节点的函数。
- [DirectionalFocusTraversalPolicyMixin.findFirstFocusInDirection]：在特定方向上查找第一个可聚焦组件的函数。

### findFirstFocusInDirection

```dart
FocusNode? findFirstFocusInDirection(
  FocusNode currentNode,
  TraversalDirection direction,
)
```

如果 `currentNode` 所属的 scope 中当前没有焦点，返回给定 `direction` 方向上应获得焦点的第一个节点。

这通常由 [inDirection] 用来确定：当调用它时如果当前没有节点获得焦点，应聚焦哪个节点。

### findLastFocus

```dart
FocusNode findLastFocus(
  FocusNode currentNode, {
  bool ignoreCurrentFocus = false,
})
```

返回焦点向后遍历、且当前没有焦点时应获得焦点的节点。

返回的节点是：当焦点向后遍历（即使用 [previous]）、且 `currentNode` 所属的最近 [FocusScopeNode] 中当前没有焦点时，应获得焦点的节点。

如果 `ignoreCurrentFocus` 为 false 或未提供，该函数会返回 `currentNode` 最近 scope 上的 [FocusScopeNode.focusedChild]（如果已设置），否则返回 [sortDescendants] 中的最后一个节点，如果没有后代节点则返回给定的 `currentNode`。

如果 `ignoreCurrentFocus` 为 true，则该算法返回 [sortDescendants] 中的最后一个节点，如果没有后代节点则返回给定的 `currentNode`。

另请参阅：

- [previous]：用于将焦点移动到上一个节点的函数。
- [DirectionalFocusTraversalPolicyMixin.findFirstFocusInDirection]：在特定方向上查找第一个可聚焦组件的函数。

### inDirection

```dart
bool inDirection(
  FocusNode currentNode,
  TraversalDirection direction,
)
```

在包含给定 [currentNode] 的焦点 scope 中，将焦点移动到给定 [direction] 方向上的下一个组件。

该方法应通过检查节点树来确定给定 [direction] 方向上下一个应接收焦点的节点，然后对所选节点调用 [FocusNode.requestFocus]。

如果成功找到节点并请求了焦点，则返回 true。

### invalidateScopeData

```dart
void invalidateScopeData(FocusScopeNode node)
```

清除本对象针对给定 [FocusScopeNode] 所关联的数据。

这用于表明焦点策略已改变模式，因此任何缓存的策略数据都应失效。例如：改变焦点移动的方向，或从方向性导航模式切换到上一个/下一个导航模式。

默认实现不做任何事。

### next

```dart
bool next(FocusNode currentNode)
```

在包含给定 [currentNode] 的焦点 scope 中，将焦点移动到下一个组件。

该方法应通过检查节点树来确定下一个应接收焦点的节点，然后对所选节点调用 [FocusNode.requestFocus]。

如果成功找到节点并请求了焦点，则返回 true。

### previous

```dart
bool previous(FocusNode currentNode)
```

在包含给定 [currentNode] 的焦点 scope 中，将焦点移动到上一个组件。

该方法应通过检查节点树来确定上一个应接收焦点的节点，然后对所选节点调用 [FocusNode.requestFocus]。

如果成功找到节点并请求了焦点，则返回 true。

### sortDescendants

```dart
Iterable<FocusNode> sortDescendants(
  Iterable<FocusNode> descendants,
  FocusNode currentNode,
)
```

将给定的 `descendants` 按焦点顺序排序。

子类应重写该方法，为 [next] 和 [previous] 使用的排序方式实现不同的算法。如果返回的可迭代对象遗漏了某个属于给定 scope 后代的节点，用户将无法通过上一个/下一个的键盘遍历到达该节点。

用于发起遍历的节点（即传给 [next] 或 [previous] 的节点）会作为 `currentNode` 传入。

在列表中保留当前节点，是该算法用来确定哪些节点与当前节点相邻的依据。如果 `currentNode` 从列表中被移除，那么调用 [next] 或 [previous] 时焦点将保持不变，且它们会返回 false。

该方法不用于方向性焦点（[inDirection]），仅用于确定 [next] 和 [previous] 的焦点顺序。

在重写该函数时，排序条目时务必使用 [mergeSort]，而不是 Dart 默认的列表排序算法，因为默认算法不是稳定的（被判定为相等的条目可能以任意顺序出现，并在多次排序之间改变位置），而 [mergeSort] 是稳定的。
