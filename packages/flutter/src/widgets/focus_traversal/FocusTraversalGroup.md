---
title: FocusTraversalGroup
slug: FocusTraversalGroup-class
---

A widget that describes the inherited focus policy for focus traversal for its descendants, grouping them into a separate traversal group.

A traversal group is treated as one entity when sorted by the traversal algorithm, so it can be used to segregate different parts of the widget tree that need to be sorted using different algorithms and/or sort orders when using an [OrderedTraversalPolicy].

Within the group, it will use the given [policy] to order the elements. The group itself will be ordered using the parent group's policy.

By default, traverses in reading order using [ReadingOrderTraversalPolicy].

To prevent the members of the group from being focused, set the [descendantsAreFocusable] attribute to false.

{@tool dartpad}
This sample shows three rows of buttons, each grouped by a [FocusTraversalGroup], each with different traversal order policies. Use tab traversal to see the order they are traversed in. The first row follows a numerical order, the second follows a lexical order (ordered to traverse right to left), and the third ignores the numerical order assigned to it and traverses in widget order.

** See code in examples/api/lib/widgets/focus_traversal/focus_traversal_group.0.dart **
{@end-tool}

See also:

- [FocusNode], for a description of the focus system.
- [WidgetOrderTraversalPolicy], a policy that relies on the widget creation order to describe the order of traversal.
- [ReadingOrderTraversalPolicy], a policy that describes the order as the natural "reading order" for the current [Directionality].
- [DirectionalFocusTraversalPolicyMixin] a mixin class that implements focus traversal in a direction.

## 构造函数

### new

```dart
FocusTraversalGroup({
  Key? key,
  FocusTraversalPolicy? policy,
  bool descendantsAreFocusable = true,
  bool descendantsAreTraversable = true,
  void Function(FocusNode)? onFocusNodeCreated,
  FocusNode? parentNode,
  required Widget child,
})
```

Creates a [FocusTraversalGroup] object.

## 静态方法

### maybeOf

```dart
FocusTraversalPolicy? maybeOf(BuildContext context)
```

Returns the [FocusTraversalPolicy] that applies to the [FocusNode] of the nearest ancestor [Focus] widget, or null, given a [BuildContext].

Will return null if it doesn't find an ancestor [Focus] or [FocusScope] widget, or doesn't find a [FocusTraversalPolicy] that applies to the node.

{@macro flutter.widgets.focus_traversal.FocusTraversalGroup.of}

See also:

- [maybeOfNode] for a similar function that will look for a policy using a given [FocusNode].
- [of] for a similar function that will throw if no [FocusTraversalPolicy] applies.

### maybeOfNode

```dart
FocusTraversalPolicy? maybeOfNode(FocusNode node)
```

Returns the [FocusTraversalPolicy] that applies to the nearest ancestor of the given [FocusNode].

Will return null if no [FocusTraversalPolicy] ancestor applies to the given [FocusNode].

The [FocusTraversalPolicy] is set by introducing a [FocusTraversalGroup] into the widget tree, which will associate a policy with the focus tree under the nearest ancestor [Focus] widget.

This function differs from [maybeOf] in that it takes a [FocusNode] and only traverses the focus tree to determine the policy in effect. Unlike this function, the [maybeOf] function takes a [BuildContext] and first walks up the widget tree to find the nearest ancestor [Focus] or [FocusScope] widget, and then calls this function with the focus node associated with that widget to determine the policy in effect.

### of

```dart
FocusTraversalPolicy of(BuildContext context)
```

Returns the [FocusTraversalPolicy] that applies to the [FocusNode] of the nearest ancestor [Focus] widget, given a [BuildContext].

Will throw a [FlutterError] in debug mode, and throw a null check exception in release mode, if no [Focus] ancestor is found, or if no [FocusTraversalPolicy] applies to the associated [FocusNode].

{@template flutter.widgets.focus_traversal.FocusTraversalGroup.of}
This function looks up the nearest ancestor [Focus] (or [FocusScope]) widget, and uses its [FocusNode] (or [FocusScopeNode]) to walk up the focus tree to find the applicable [FocusTraversalPolicy] for that node.

Calling this function does not create a rebuild dependency because changing the traversal order doesn't change the widget tree, so nothing needs to be rebuilt as a result of an order change.

The [FocusTraversalPolicy] is set by introducing a [FocusTraversalGroup] into the widget tree, which will associate a policy with the focus tree under the nearest ancestor [Focus] widget.
{@endtemplate}

See also:

- [maybeOf] for a similar function that will return null if no [FocusTraversalGroup] ancestor is found.
- [maybeOfNode] for a function that will look for a policy using a given [FocusNode], and return null if no policy applies.

## 实例属性

### child
The child widget of this [FocusTraversalGroup].

{@macro flutter.widgets.ProxyWidget.child}

### descendantsAreFocusable
{@macro flutter.widgets.Focus.descendantsAreFocusable}

### descendantsAreTraversable
{@macro flutter.widgets.Focus.descendantsAreTraversable}

### onFocusNodeCreated
Called when the [FocusNode] of this widget is created.

### parentNode
The optional parent node to use when reparenting this group's [FocusNode].

If null, the enclosing [FocusScope] is used as the parent, which mirrors the widget tree and is typically what is desired.

Setting this attaches the group (and the focus subtree below it) to the given node instead of the enclosing [FocusScope], which is useful to keep a subtree's focus independent from the surrounding focus tree (for example, so each [View] forms its own focus root).

Defaults to null.

### policy
The policy used to move the focus from one focus node to another when traversing them using a keyboard.

If not specified, traverses in reading order using [ReadingOrderTraversalPolicy].

See also:

- [FocusTraversalPolicy] for the API used to impose traversal order policy.
- [WidgetOrderTraversalPolicy] for a traversal policy that traverses nodes in the order they are added to the widget tree.
- [ReadingOrderTraversalPolicy] for a traversal policy that traverses nodes in the reading order defined in the widget tree, and then top to bottom.

