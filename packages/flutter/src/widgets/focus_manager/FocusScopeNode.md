---
title: FocusScopeNode
slug: FocusScopeNode-class
---

A subclass of [FocusNode] that acts as a scope for its descendants, maintaining information about which descendant is currently or was last focused.

_Please see the [FocusScope] and [Focus] widgets, which are utility widgets that manage their own [FocusScopeNode]s and [FocusNode]s, respectively. If they aren't appropriate, [FocusScopeNode]s can be managed directly._

[FocusScopeNode] organizes [FocusNode]s into _scopes_. Scopes form sub-trees of nodes that can be traversed as a group. Within a scope, the most recent nodes to have focus are remembered, and if a node is focused and then removed, the original node receives focus again.

From a [FocusScopeNode], calling [setFirstFocus], sets the given focus scope as the [focusedChild] of this node, adopting if it isn't already part of the focus tree.

{@macro flutter.widgets.FocusNode.lifecycle}
{@macro flutter.widgets.FocusNode.keyEvents}

See also:

- [Focus], a widget that manages a [FocusNode] and provides access to focus information and actions to its descendant widgets.
- [FocusManager], a singleton that manages the primary focus and distributes key events to focused nodes.

## 构造函数

### new

```dart
FocusScopeNode({
  String? debugLabel,
  FocusOnKeyEventCallback? onKeyEvent,
  FocusOnKeyCallback? onKey,
  bool skipTraversal,
  bool canRequestFocus,
  TraversalEdgeBehavior traversalEdgeBehavior =
      TraversalEdgeBehavior.closedLoop,
  TraversalEdgeBehavior directionalTraversalEdgeBehavior =
      TraversalEdgeBehavior.stop,
})
```

Creates a [FocusScopeNode].

All parameters are optional.

## 实例属性

### directionalTraversalEdgeBehavior
Controls the directional transfer of focus when the focus is on the first or last item.

Changing this field value has no immediate effect on the UI. Instead, next time focus traversal takes place [FocusTraversalPolicy] will read this value and apply the new behavior.

### focusedChild
no setter
Returns the child of this node that should receive focus if this scope node receives focus.

If [hasFocus] is true, then this points to the child of this node that is currently focused.

Returns null if there is no currently focused child.

### isFirstFocus
no setter
Returns true if this scope is the focused child of its parent scope.

### traversalChildren
override
no setter
An iterator over the children that are allowed to be traversed by the [FocusTraversalPolicy].

Will return an empty iterable if this scope node is not focusable, or if [descendantsAreFocusable] is false.

See also:

- [traversalDescendants], which traverses all of the node's descendants, not just the immediate children.

### traversalDescendants
override
no setter
Returns all descendants which do not have the [skipTraversal] and do have the [canRequestFocus] flag set.

Will return an empty iterable if this scope node is not focusable, or if [descendantsAreFocusable] is false.

### traversalEdgeBehavior
Controls the transfer of focus beyond the first and the last items of a [FocusScopeNode].

Changing this field value has no immediate effect on the UI. Instead, next time focus traversal takes place [FocusTraversalPolicy] will read this value and apply the new behavior.

## 实例方法

### autofocus

```dart
void autofocus(FocusNode node)
```

If this scope lacks a focus, request that the given node become the focus.

If the given node is not yet part of the focus tree, then add it as a child of this node.

Useful for widgets that wish to grab the focus if no other widget already has the focus.

The node is notified that it has received the primary focus in a microtask, so notification may lag the request by up to one frame.

### requestScopeFocus

```dart
void requestScopeFocus()
```

Requests that the scope itself receive focus, without trying to find a descendant that should receive focus.

This is used only if you want to park the focus on a scope itself.

### setFirstFocus

```dart
void setFirstFocus(FocusScopeNode scope)
```

Make the given [scope] the active child scope for this scope.

If the given [scope] is not yet a part of the focus tree, then add it to the tree as a child of this scope. If it is already part of the focus tree, the given scope must be a descendant of this scope.

