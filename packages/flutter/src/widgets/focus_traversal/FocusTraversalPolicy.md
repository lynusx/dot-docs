---
title: FocusTraversalPolicy
slug: FocusTraversalPolicy-class
---

Determines how focusable widgets are traversed within a [FocusTraversalGroup].

The focus traversal policy is what determines which widget is "next", "previous", or in a direction from the widget associated with the currently focused [FocusNode] (usually a [Focus] widget).

One of the pre-defined subclasses may be used, or define a custom policy to create a unique focus order.

When defining your own, your subclass should implement [sortDescendants] to provide the order in which you would like the descendants to be traversed.

See also:

- [FocusNode], for a description of the focus system.
- [FocusTraversalGroup], a widget that groups together and imposes a traversal policy on the [Focus] nodes below it in the widget hierarchy.
- [FocusNode], which is affected by the traversal policy.
- [WidgetOrderTraversalPolicy], a policy that relies on the widget creation order to describe the order of traversal.
- [ReadingOrderTraversalPolicy], a policy that describes the order as the natural "reading order" for the current [Directionality].
- [OrderedTraversalPolicy], a policy that describes the order explicitly using [FocusTraversalOrder] widgets.
- [DirectionalFocusTraversalPolicyMixin] a mixin class that implements focus traversal in a direction.

## 构造函数

### new

```dart
const FocusTraversalPolicy({
  TraversalRequestFocusCallback? requestFocusCallback,
})
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

{@template flutter.widgets.FocusTraversalPolicy.requestFocusCallback}
The `requestFocusCallback` can be used to override the default behavior of the focus requests. If `requestFocusCallback` is null, it defaults to [FocusTraversalPolicy.defaultTraversalRequestFocusCallback].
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

The default value for [requestFocusCallback]. Requests focus from `node` and ensures the node is visible by calling [Scrollable.ensureVisible].

## 实例属性

### requestFocusCallback
The callback used to move the focus from one focus node to another when traversing them using a keyboard. By default it requests focus on the next node and ensures the node is visible if it's in a scrollable.

## 实例方法

### changedScope

```dart
void changedScope({FocusNode? node, FocusScopeNode? oldScope})
```

This is called whenever the given [node] is re-parented into a new scope, so that the policy has a chance to update or invalidate any cached data that it maintains per scope about the node.

The [oldScope] is the previous scope that this node belonged to, if any.

The default implementation does nothing.

### findFirstFocus

```dart
FocusNode? findFirstFocus(
  FocusNode currentNode, {
  bool ignoreCurrentFocus = false,
})
```

Returns the node that should receive focus if focus is traversing forwards, and there is no current focus.

The node returned is the node that should receive focus if focus is traversing forwards (i.e. with [next]), and there is no current focus in the nearest [FocusScopeNode] that `currentNode` belongs to.

If `ignoreCurrentFocus` is false or not given, this function returns the [FocusScopeNode.focusedChild], if set, on the nearest scope of the `currentNode`, otherwise, returns the first node from [sortDescendants], or the given `currentNode` if there are no descendants.

If `ignoreCurrentFocus` is true, then the algorithm returns the first node from [sortDescendants], or the given `currentNode` if there are no descendants.

See also:

- [next], the function that is called to move the focus to the next node.
- [DirectionalFocusTraversalPolicyMixin.findFirstFocusInDirection], a function that finds the first focusable widget in a particular direction.

### findFirstFocusInDirection

```dart
FocusNode? findFirstFocusInDirection(
  FocusNode currentNode,
  TraversalDirection direction,
)
```

Returns the first node in the given `direction` that should receive focus if there is no current focus in the scope to which the `currentNode` belongs.

This is typically used by [inDirection] to determine which node to focus if it is called when no node is currently focused.

### findLastFocus

```dart
FocusNode findLastFocus(
  FocusNode currentNode, {
  bool ignoreCurrentFocus = false,
})
```

Returns the node that should receive focus if focus is traversing backwards, and there is no current focus.

The node returned is the one that should receive focus if focus is traversing backwards (i.e. with [previous]), and there is no current focus in the nearest [FocusScopeNode] that `currentNode` belongs to.

If `ignoreCurrentFocus` is false or not given, this function returns the [FocusScopeNode.focusedChild], if set, on the nearest scope of the `currentNode`, otherwise, returns the last node from [sortDescendants], or the given `currentNode` if there are no descendants.

If `ignoreCurrentFocus` is true, then the algorithm returns the last node from [sortDescendants], or the given `currentNode` if there are no descendants.

See also:

- [previous], the function that is called to move the focus to the previous node.
- [DirectionalFocusTraversalPolicyMixin.findFirstFocusInDirection], a function that finds the first focusable widget in a particular direction.

### inDirection

```dart
bool inDirection(
  FocusNode currentNode,
  TraversalDirection direction,
)
```

Focuses the next widget in the given [direction] in the focus scope that contains the given [currentNode].

This should determine what the next node to receive focus in the given [direction] should be by inspecting the node tree, and then calling [FocusNode.requestFocus] on the node that has been selected.

Returns true if it successfully found a node and requested focus.

### invalidateScopeData

```dart
void invalidateScopeData(FocusScopeNode node)
```

Clears the data associated with the given [FocusScopeNode] for this object.

This is used to indicate that the focus policy has changed its mode, and so any cached policy data should be invalidated. For example, changing the direction in which focus is moving, or changing from directional to next/previous navigation modes.

The default implementation does nothing.

### next

```dart
bool next(FocusNode currentNode)
```

Focuses the next widget in the focus scope that contains the given [currentNode].

This should determine what the next node to receive focus should be by inspecting the node tree, and then calling [FocusNode.requestFocus] on the node that has been selected.

Returns true if it successfully found a node and requested focus.

### previous

```dart
bool previous(FocusNode currentNode)
```

Focuses the previous widget in the focus scope that contains the given [currentNode].

This should determine what the previous node to receive focus should be by inspecting the node tree, and then calling [FocusNode.requestFocus] on the node that has been selected.

Returns true if it successfully found a node and requested focus.

### sortDescendants

```dart
Iterable<FocusNode> sortDescendants(
  Iterable<FocusNode> descendants,
  FocusNode currentNode,
)
```

Sorts the given `descendants` into focus order.

Subclasses should override this to implement a different sort for [next] and [previous] to use in their ordering. If the returned iterable omits a node that is a descendant of the given scope, then the user will be unable to use next/previous keyboard traversal to reach that node.

The node used to initiate the traversal (the one passed to [next] or [previous]) is passed as `currentNode`.

Having the current node in the list is what allows the algorithm to determine which nodes are adjacent to the current node. If the `currentNode` is removed from the list, then the focus will be unchanged when [next] or [previous] are called, and they will return false.

This is not used for directional focus ([inDirection]), only for determining the focus order for [next] and [previous].

When implementing an override for this function, be sure to use [mergeSort] instead of Dart's default list sorting algorithm when sorting items, since the default algorithm is not stable (items deemed to be equal can appear in arbitrary order, and change positions between sorts), whereas [mergeSort] is stable.

