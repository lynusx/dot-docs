---
title: LexicalFocusOrder
slug: LexicalFocusOrder-class
---

Can be given to a [FocusTraversalOrder] widget to use a String to assign a lexical order to a widget subtree that is using a [OrderedTraversalPolicy] to define the order in which widgets should be traversed with the keyboard.

This sorts strings using Dart's default string comparison, which is not locale-specific.

{@macro flutter.widgets.FocusOrder.comparable}

See also:

- [FocusTraversalOrder], a widget that assigns an order to a widget subtree for the [OrderedTraversalPolicy] to use.

## 构造函数

### new

```dart
const LexicalFocusOrder(String order)
```

Creates an object that describes a focus traversal order lexically.

## 实例属性

### order
The String that defines the lexical order to assign to the widget subtree using [FocusTraversalOrder].

Determines the placement of this widget in a sequence of widgets that defines the order in which this node is traversed by the focus policy.

Lower lexical values will be traversed first (e.g. 'a' comes before 'z').

