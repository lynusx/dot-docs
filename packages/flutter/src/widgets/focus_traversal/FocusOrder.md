---
title: FocusOrder
slug: FocusOrder-class
---

Base class for all sort orders for [OrderedTraversalPolicy] traversal.

{@template flutter.widgets.FocusOrder.comparable}
Only orders of the same type are comparable. If a set of widgets in the same [FocusTraversalGroup] contains orders that are not comparable with each other, it will assert, since the ordering between such keys is undefined. To avoid collisions, use a [FocusTraversalGroup] to group similarly ordered widgets together.

When overriding, [FocusOrder.doCompare] must be overridden instead of [FocusOrder.compareTo], which calls [FocusOrder.doCompare] to do the actual comparison.
{@endtemplate}

See also:

- [FocusTraversalGroup], a widget that groups together and imposes a traversal policy on the [Focus] nodes below it in the widget hierarchy.
- [FocusTraversalOrder], a widget that assigns an order to a widget subtree for the [OrderedTraversalPolicy] to use.
- [NumericFocusOrder], for a focus order that describes its order with a `double`.
- [LexicalFocusOrder], a focus order that assigns a string-based lexical traversal order to a [FocusTraversalOrder] widget.

## 构造函数

### new

```dart
const FocusOrder()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例方法

### compareTo

```dart
int compareTo(FocusOrder other)
```

override
Compares this object to another [Comparable].

When overriding [FocusOrder], implement [doCompare] instead of this function to do the actual comparison.

Returns a value like a [Comparator] when comparing `this` to [other]. That is, it returns a negative integer if `this` is ordered before [other], a positive integer if `this` is ordered after [other], and zero if `this` and [other] are ordered together.

The [other] argument must be a value that is comparable to this object.

### doCompare

```dart
int doCompare(covariant FocusOrder other)
```

The subclass implementation called by [compareTo] to compare orders.

The argument is guaranteed to be of the same [runtimeType] as this object.

The method should return a negative number if this object comes earlier in the sort order than the `other` argument; and a positive number if it comes later in the sort order than `other`. Returning zero causes the system to fall back to the secondary sort order defined by [OrderedTraversalPolicy.secondary]

