---
title: FocusTraversalOrder
slug: FocusTraversalOrder-class
---

An inherited widget that describes the order in which its child subtree should be traversed.

{@macro flutter.widgets.FocusOrder.comparable}

The order for a widget is determined by the [FocusOrder] returned by [FocusTraversalOrder.of] for a particular context.

## 构造函数

### new

```dart
const FocusTraversalOrder({
  Key? key,
  required FocusOrder order,
  required Widget child,
})
```

Creates an inherited widget used to describe the focus order of the [child] subtree.

## 静态方法

### maybeOf

```dart
FocusOrder? maybeOf(BuildContext context)
```

Finds the [FocusOrder] in the nearest ancestor [FocusTraversalOrder] widget.

It does not create a rebuild dependency because changing the traversal order doesn't change the widget tree, so nothing needs to be rebuilt as a result of an order change.

If no [FocusTraversalOrder] ancestor exists, or the order is null, returns null.

### of

```dart
FocusOrder of(BuildContext context)
```

Finds the [FocusOrder] in the nearest ancestor [FocusTraversalOrder] widget.

It does not create a rebuild dependency because changing the traversal order doesn't change the widget tree, so nothing needs to be rebuilt as a result of an order change.

If no [FocusTraversalOrder] ancestor exists, or the order is null, this will assert in debug mode, and throw an exception in release mode.

## 实例属性

### order
The order for the widget descendants of this [FocusTraversalOrder].

