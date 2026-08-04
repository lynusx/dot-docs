---
title: ExcludeFocusTraversal
slug: ExcludeFocusTraversal-class
---

A widget that controls whether or not the descendants of this widget are traversable.

Does not affect the value of [FocusNode.skipTraversal] of the descendants.

See also:

- [Focus], a widget for adding and managing a [FocusNode] in the widget tree.
- [ExcludeFocus], a widget that excludes its descendants from focusability.
- [FocusTraversalGroup], a widget that groups widgets for focus traversal, and can also be used in the same way as this widget by setting its `descendantsAreFocusable` attribute.

## 构造函数

### new

```dart
const ExcludeFocusTraversal({
  Key? key,
  bool excluding = true,
  required Widget child,
})
```

Const constructor for [ExcludeFocusTraversal] widget.

## 实例属性

### child
The child widget of this [ExcludeFocusTraversal].

{@macro flutter.widgets.ProxyWidget.child}

### excluding
If true, will make this widget's descendants untraversable.

Defaults to true.

Does not affect the value of [FocusNode.skipTraversal] on the descendants.

See also:

- [Focus.descendantsAreTraversable], the attribute of a [Focus] widget that controls this same property for focus widgets.
- [FocusTraversalGroup], a widget used to group together and configure the focus traversal policy for a widget subtree that has a `descendantsAreFocusable` parameter to conditionally block focus for a subtree.

