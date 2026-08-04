---
title: DirectionalFocusTraversalPolicyMixin
slug: DirectionalFocusTraversalPolicyMixin-mixin
---

A mixin class that provides an implementation for finding a node in a particular direction.

This can be mixed in to other [FocusTraversalPolicy] implementations that only want to implement new next/previous policies.

Since hysteresis in the navigation order is undesirable, this implementation maintains a stack of previous locations that have been visited on the policy data for the affected [FocusScopeNode]. If the previous direction was the opposite of the current direction, then the this policy will request focus on the previously focused node. Change to another direction other than the current one or its opposite will clear the stack.

For instance, if the focus moves down, down, down, and then up, up, up, it will follow the same path through the widgets in both directions. However, if it moves down, down, down, left, right, and then up, up, up, it may not follow the same path on the way up as it did on the way down, since changing the axis of motion resets the history.

This class implements an algorithm that considers an band extending along the direction of movement within the [FocusScope], the width or height (depending on direction) of the currently focused widget, and finds the closest widget inthat band along the direction of movement. If nothing is found in that band,then it picks the widget with an edge closest to the band in the perpendicular direction. If two out-of-band widgets are the same distance from the band, then it picks the one closest along the direction of movement. When reaching the edge in the direction specified by [FocusScope], different behaviors are taken according to [FocusScopeNode.directionalTraversalEdgeBehavior]. For [TraversalEdgeBehavior.closedLoop], the algorithm will reselect the farthest node in the opposite direction within the band. For [TraversalEdgeBehavior.parentScope], the band will extend to the parent [FocusScopeNode],and if it is still an edge node in the parent, it will continue to search according to the parent's [FocusScopeNode.directionalTraversalEdgeBehavior], If there is no parent scope above the current scope, fallback to [TraversalEdgeBehavior.closedLoop] behavior. For [TraversalEdgeBehavior.leaveFlutterView], the focus will be lost. For [TraversalEdgeBehavior.stop], the current focused element will remain.

The goal of this algorithm is to pick a widget that (to the user) doesn't appear to traverse along the wrong axis, as it might if it only sorted widgets by distance along one axis, but also jumps to the next logical widget in a direction without skipping over widgets.

See also:

- [FocusNode], for a description of the focus system.
- [FocusTraversalGroup], a widget that groups together and imposes a traversal policy on the [Focus] nodes below it in the widget hierarchy.
- [WidgetOrderTraversalPolicy], a policy that relies on the widget creation order to describe the order of traversal.
- [ReadingOrderTraversalPolicy], a policy that describes the order as the natural "reading order" for the current [Directionality].
- [OrderedTraversalPolicy], a policy that describes the order explicitly using [FocusTraversalOrder] widgets.

## 实例方法

### inDirection

```dart
bool inDirection(
  FocusNode currentNode,
  TraversalDirection direction,
)
```

override
Focuses the next widget in the given [direction] in the [FocusScope] that contains the [currentNode].

This determines what the next node to receive focus in the given [direction] will be by inspecting the node tree, and then calling [FocusNode.requestFocus] on it.

Returns true if it successfully found a node and requested focus.

Maintains a stack of previous locations that have been visited on the policy data for the affected [FocusScopeNode]. If the previous direction was the opposite of the current direction, then the this policy will request focus on the previously focused node. Change to another direction other than the current one or its opposite will clear the stack.

If this function returns true when called by a subclass, then the subclass should return true and not request focus from any node.

