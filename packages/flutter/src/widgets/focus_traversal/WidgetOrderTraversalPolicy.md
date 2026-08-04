---
title: WidgetOrderTraversalPolicy
slug: WidgetOrderTraversalPolicy-class
---

A [FocusTraversalPolicy] that traverses the focus order in widget hierarchy order.

This policy is used when the order desired is the order in which widgets are created in the widget hierarchy.

See also:

- [FocusNode], for a description of the focus system.
- [FocusTraversalGroup], a widget that groups together and imposes a traversal policy on the [Focus] nodes below it in the widget hierarchy.
- [ReadingOrderTraversalPolicy], a policy that describes the order as the natural "reading order" for the current [Directionality].
- [DirectionalFocusTraversalPolicyMixin] a mixin class that implements focus traversal in a direction.
- [OrderedTraversalPolicy], a policy that describes the order explicitly using [FocusTraversalOrder] widgets.

## 构造函数

### new

```dart
WidgetOrderTraversalPolicy({
  TraversalRequestFocusCallback? requestFocusCallback,
})
```

Constructs a traversal policy that orders widgets for keyboard traversal based on the widget hierarchy order.

{@macro flutter.widgets.FocusTraversalPolicy.requestFocusCallback}

