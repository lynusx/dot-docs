---
title: NumericFocusOrder
slug: NumericFocusOrder-class
---

Can be given to a [FocusTraversalOrder] widget to assign a numerical order to a widget subtree that is using a [OrderedTraversalPolicy] to define the order in which widgets should be traversed with the keyboard.

{@macro flutter.widgets.FocusOrder.comparable}

See also:

- [FocusTraversalOrder], a widget that assigns an order to a widget subtree for the [OrderedTraversalPolicy] to use.

## 构造函数

### new

```dart
const NumericFocusOrder(double order)
```

Creates an object that describes a focus traversal order numerically.

## 实例属性

### order
The numerical order to assign to the widget subtree using [FocusTraversalOrder].

Determines the placement of this widget in a sequence of widgets that defines the order in which this node is traversed by the focus policy.

Lower values will be traversed first.

