---
title: OrderedTraversalPolicy
slug: OrderedTraversalPolicy-class
---

A [FocusTraversalPolicy] that orders nodes by an explicit order that resides in the nearest [FocusTraversalOrder] widget ancestor.

{@macro flutter.widgets.FocusOrder.comparable}

{@tool dartpad}
This sample shows how to assign a traversal order to a widget. In the example, the focus order goes from bottom right (the "One" button) to top left (the "Six" button).

** See code in examples/api/lib/widgets/focus_traversal/ordered_traversal_policy.0.dart **
{@end-tool}

See also:

- [FocusTraversalGroup], a widget that groups together and imposes a traversal policy on the [Focus] nodes below it in the widget hierarchy.
- [WidgetOrderTraversalPolicy], a policy that relies on the widget creation order to describe the order of traversal.
- [ReadingOrderTraversalPolicy], a policy that describes the order as the natural "reading order" for the current [Directionality].
- [NumericFocusOrder], a focus order that assigns a numeric traversal order to a [FocusTraversalOrder] widget.
- [LexicalFocusOrder], a focus order that assigns a string-based lexical traversal order to a [FocusTraversalOrder] widget.
- [FocusOrder], an abstract base class for all types of focus traversal orderings.

## 构造函数

### new

```dart
OrderedTraversalPolicy({
  FocusTraversalPolicy? secondary,
  TraversalRequestFocusCallback? requestFocusCallback,
})
```

Constructs a traversal policy that orders widgets for keyboard traversal based on an explicit order.

If [secondary] is null, it will default to [ReadingOrderTraversalPolicy].

## 实例属性

### secondary
This is the policy that is used when a node doesn't have an order assigned, or when multiple nodes have orders which are identical.

If not set, this defaults to [ReadingOrderTraversalPolicy].

This policy determines the secondary sorting order of nodes which evaluate as having an identical order (including those with no order specified).

Nodes with no order specified will be sorted after nodes with an explicit order.

