---
title: FocusNode
slug: FocusNode-class
---

An object that can be used by a stateful widget to obtain the keyboard focus and to handle keyboard events.

_Please see the [Focus] and [FocusScope] widgets, which are utility widgets that manage their own [FocusNode]s and [FocusScopeNode]s, respectively. If they aren't appropriate, [FocusNode]s can be managed directly, but doing this is rare._

[FocusNode]s are persistent objects that form a _focus tree_ that is a representation of the widgets in the hierarchy that are interested in focus. A focus node might need to be created if it is passed in from an ancestor of a [Focus] widget to control the focus of the children from the ancestor, or a widget might need to host one if the widget subsystem is not being used, or if the [Focus] and [FocusScope] widgets provide insufficient control.

[FocusNode]s are organized into _scopes_ (see [FocusScopeNode]), which form sub-trees of nodes that restrict traversal to a group of nodes. Within a scope, the most recent nodes to have focus are remembered, and if a node is focused and then unfocused, the previous node receives focus again.

The focus node hierarchy can be traversed using the [parent], [children], [ancestors] and [descendants] accessors.

[FocusNode]s are [ChangeNotifier]s, so a listener can be registered to receive a notification when the focus changes. Listeners will also be notified when [skipTraversal], [canRequestFocus], [descendantsAreFocusable], and [descendantsAreTraversable] properties are updated. If the [Focus] and [FocusScope] widgets are being used to manage the nodes, consider establishing an [InheritedWidget] dependency on them by calling [Focus.of] or [FocusScope.of] instead. [FocusNode.hasFocus] can also be used to establish a similar dependency, especially if all that is needed is to determine whether or not the widget is focused at build time.

To see the focus tree in the debug console, call [debugDumpFocusTree]. To get the focus tree as a string, call [debugDescribeFocusTree].

{@template flutter.widgets.FocusNode.lifecycle}
## Lifecycle

There are several actors involved in the lifecycle of a [FocusNode]/[FocusScopeNode]. They are created and disposed by their _owner_, attached, detached, and re-parented using a [FocusAttachment] by their _host_ (which must be owned by the [State] of a [StatefulWidget]), and they are managed by the [FocusManager]. Different parts of the [FocusNode] API are intended for these different actors.

[FocusNode]s (and hence [FocusScopeNode]s) are persistent objects that form part of a _focus tree_ that is a sparse representation of the widgets in the hierarchy that are interested in receiving keyboard events. They must be managed like other persistent state, which is typically done by a [StatefulWidget] that owns the node. A stateful widget that owns a focus scope node must call [dispose] from its [State.dispose] method.

Once created, a [FocusNode] must be attached to the widget tree via a [FocusAttachment] object. This attachment is created by calling [attach], usually from the [State.initState] method. If the hosting widget is updated to have a different focus node, then the updated node needs to be attached in [State.didUpdateWidget], after calling [FocusAttachment.detach] on the previous [FocusAttachment].

Because [FocusNode]s form a sparse representation of the widget tree, they must be updated whenever the widget tree is rebuilt. This is done by calling [FocusAttachment.reparent], usually from the [State.build] or [State.didChangeDependencies] methods of the widget that represents the focused region, so that the [BuildContext] assigned to the [FocusScopeNode] can be tracked (the context is used to obtain the [RenderObject], from which the geometry of focused regions can be determined).

Creating a [FocusNode] each time [State.build] is invoked will cause the focus to be lost each time the widget is built, which is usually not desired behavior (call [unfocus] if losing focus is desired).

If, as is common, the hosting [StatefulWidget] is also the owner of the focus node, then it will also call [dispose] from its [State.dispose] (in which case the [FocusAttachment.detach] may be skipped, since dispose will automatically detach). If another object owns the focus node, then it must call [dispose] when the node is done being used.
{@endtemplate}

{@template flutter.widgets.FocusNode.keyEvents}
## Key Event Propagation

The [FocusManager] receives key events from [HardwareKeyboard] and will pass them to the focused nodes. It starts with the node with the primary focus, and will call the [onKeyEvent] callback for that node. If the callback returns [KeyEventResult.ignored], indicating that it did not handle the event, the [FocusManager] will move to the parent of that node and call its [onKeyEvent]. If that [onKeyEvent] returns [KeyEventResult.handled], then it will stop propagating the event. If it reaches the root [FocusScopeNode], [FocusManager.rootScope], the event is discarded.
{@endtemplate}

## Focus Traversal

The term _traversal_, sometimes called _tab traversal_, refers to moving the focus from one widget to the next in a particular order (also sometimes referred to as the _tab order_, since the TAB key is often bound to the action to move to the next widget).

To give focus to the logical _next_ or _previous_ widget in the UI, call the [nextFocus] or [previousFocus] methods. To give the focus to a widget in a particular direction, call the [focusInDirection] method.

The policy for what the _next_ or _previous_ widget is, or the widget in a particular direction, is determined by the [FocusTraversalPolicy] in force.

The ambient policy is determined by looking up the widget hierarchy for a [FocusTraversalGroup] widget, and obtaining the focus traversal policy from it. Different focus nodes can inherit difference policies, so part of the app can go in a predefined order (using [OrderedTraversalPolicy]), and part can go in reading order (using [ReadingOrderTraversalPolicy]), depending upon the use case.

Predefined policies include [WidgetOrderTraversalPolicy], [ReadingOrderTraversalPolicy], [OrderedTraversalPolicy], and [DirectionalFocusTraversalPolicyMixin], but custom policies can be built based upon these policies. See [FocusTraversalPolicy] for more information.

{@tool dartpad}
This example shows how a FocusNode should be managed if not using the [Focus] or [FocusScope] widgets. See the [Focus] widget for a similar example using [Focus] and [FocusScope] widgets.

** See code in examples/api/lib/widgets/focus_manager/focus_node.0.dart **
{@end-tool}

See also:

- [Focus], a widget that manages a [FocusNode] and provides access to focus information and actions to its descendant widgets.
- [FocusTraversalGroup], a widget used to group together and configure the focus traversal policy for a widget subtree.
- [FocusManager], a singleton that manages the primary focus and distributes key events to focused nodes.
- [FocusTraversalPolicy], a class used to determine how to move the focus to other nodes.

## 构造函数

### new

```dart
FocusNode({
  String? debugLabel,
  FocusOnKeyCallback? onKey,
  FocusOnKeyEventCallback? onKeyEvent,
  bool skipTraversal = false,
  bool canRequestFocus = true,
  bool descendantsAreFocusable = true,
  bool descendantsAreTraversable = true,
})
```

Creates a focus node.

The [debugLabel] is ignored on release builds.

To receive key events that focuses on this node, pass a listener to `onKeyEvent`.

## 实例属性

### ancestors
no setter
An [Iterable] over the ancestors of this node.

Iterates the ancestors of this node starting at the parent and iterating over successively more remote ancestors of this node, ending at the root [FocusScopeNode] ([FocusManager.rootScope]).

### canRequestFocus
no setter
If true, this focus node may request the primary focus.

Defaults to true. Set to false if you want this node to do nothing when [requestFocus] is called on it.

If set to false on a [FocusScopeNode], will cause all of the children of the scope node to not be focusable.

If set to false on a [FocusNode], it will not affect the focusability of children of the node.

The [hasFocus] member can still return true if this node is the ancestor of a node with primary focus.

This is different than [skipTraversal] because [skipTraversal] still allows the node to be focused, just not traversed to via the [FocusTraversalPolicy].

Setting [canRequestFocus] to false implies that the node will also be skipped for traversal purposes.

See also:

- [FocusTraversalGroup], a widget used to group together and configure the focus traversal policy for a widget subtree.
- [FocusTraversalPolicy], a class that can be extended to describe a traversal policy.

### children
no setter
An iterator over the children of this node.

### context
no setter
The context that was supplied to [attach].

This is typically the context for the widget that is being focused, as it is used to determine the bounds of the widget.

### debugLabel
no setter
A debug label that is used for diagnostic output.

Will always return null in release builds.

### descendants
no setter
An [Iterable] over the hierarchy of children below this one, in depth-first order.

### descendantsAreFocusable
no setter
If false, will disable focus for all of this node's descendants.

Defaults to true. Does not affect focusability of this node: for that, use [canRequestFocus].

If any descendants are focused when this is set to false, they will be unfocused. When [descendantsAreFocusable] is set to true again, they will not be refocused, although they will be able to accept focus again.

Does not affect the value of [canRequestFocus] on the descendants.

If a descendant node loses focus when this value is changed, the focus will move to the scope enclosing this node.

See also:

- [ExcludeFocus], a widget that uses this property to conditionally exclude focus for a subtree.
- [descendantsAreTraversable], which makes this widget's descendants untraversable.
- [ExcludeFocusTraversal], a widget that conditionally excludes focus traversal for a subtree.
- [Focus], a widget that exposes this setting as a parameter.
- [FocusTraversalGroup], a widget used to group together and configure the focus traversal policy for a widget subtree that also has a `descendantsAreFocusable` parameter that prevents its children from being focused.

### descendantsAreTraversable
no setter
If false, tells the focus traversal policy to skip over for all of this node's descendants for purposes of the traversal algorithm.

Defaults to true. Does not affect the focus traversal of this node: for that, use [skipTraversal].

Does not affect the value of [FocusNode.skipTraversal] on the descendants. Does not affect focusability of the descendants.

See also:

- [ExcludeFocusTraversal], a widget that uses this property to conditionally exclude focus traversal for a subtree.
- [descendantsAreFocusable], which makes this widget's descendants unfocusable.
- [ExcludeFocus], a widget that conditionally excludes focus for a subtree.
- [FocusTraversalGroup], a widget used to group together and configure the focus traversal policy for a widget subtree that also has an `descendantsAreFocusable` parameter that prevents its children from being focused.

### enclosingScope
no setter
Returns the nearest enclosing scope node above this node, or null if the node has not yet be added to the focus tree.

If this node is itself a scope, this will only return ancestors of this scope.

Use [nearestScope] to start at this node instead of above it.

### hasFocus
no setter
Whether this node has input focus.

A [FocusNode] has focus when it is an ancestor of a node that returns true from [hasPrimaryFocus], or it has the primary focus itself.

The [hasFocus] accessor is different from [hasPrimaryFocus] in that [hasFocus] is true if the node is anywhere in the focus chain, but for [hasPrimaryFocus] the node must to be at the end of the chain to return true.

A node that returns true for [hasFocus] will receive key events if none of its focused descendants returned true from their [onKey] handler.

This object is a [ChangeNotifier], and notifies its [Listenable] listeners (registered via [addListener]) whenever this value changes.

See also:

- [Focus.isAt], which is a static method that will return the focus state of the nearest ancestor [Focus] widget's focus node.

### hasPrimaryFocus
no setter
Returns true if this node currently has the application-wide input focus.

A [FocusNode] has the primary focus when the node is focused in its nearest ancestor [FocusScopeNode] and [hasFocus] is true for all its ancestor nodes, but none of its descendants.

This is different from [hasFocus] in that [hasFocus] is true if the node is anywhere in the focus chain, but here the node has to be at the end of the chain to return true.

A node that returns true for [hasPrimaryFocus] will be the first node to receive key events through its [onKey] handler.

This object notifies its listeners whenever this value changes.

### highlightMode
no setter
Returns the [FocusHighlightMode] that is currently in effect for this node.

### nearestScope
no setter
Returns the nearest enclosing scope node above this node, including this node, if it's a scope.

Returns null if no scope is found.

Use [enclosingScope] to look for scopes above this node.

### offset
no setter
Returns the global offset to the upper left corner of the attached widget's [RenderObject], in logical units.

Offset is the offset of the transformed widget in global coordinates.

### onKey
Called if this focus node receives a key event while focused (i.e. when [hasFocus] returns true).

This property is deprecated and will be removed at a future date. Use [onKeyEvent] instead.

This is a legacy API based on [RawKeyEvent] and will be deprecated in the future. Prefer [onKeyEvent] instead.

{@macro flutter.widgets.FocusNode.keyEvents}

### onKeyEvent
Called if this focus node receives a key event while focused (i.e. when [hasFocus] returns true).

{@macro flutter.widgets.FocusNode.keyEvents}

### parent
no setter
Returns the parent node for this object.

All nodes except for the root [FocusScopeNode] ([FocusManager.rootScope]) will be given a parent when they are added to the focus tree, which is done using [FocusAttachment.reparent].

### rect
no setter
Returns the global rectangle of the attached widget's [RenderObject], in logical units.

Rect is the rectangle of the transformed widget in global coordinates.

### size
no setter
Returns the size of the attached widget's [RenderObject], in logical units.

Size is the size of the transformed widget in global coordinates.

### skipTraversal
no setter
If true, tells the focus traversal policy to skip over this node for purposes of the traversal algorithm.

This may be used to place nodes in the focus tree that may be focused, but not traversed, allowing them to receive key events as part of the focus chain, but not be traversed to via focus traversal.

This is different from [canRequestFocus] because it only implies that the node can't be reached via traversal, not that it can't be focused. It may still be focused explicitly.

### traversalChildren
no setter
An iterator over the children that are allowed to be traversed by the [FocusTraversalPolicy].

Returns the list of focusable, traversable children of this node, regardless of those settings on this focus node. Will return an empty iterable if [descendantsAreFocusable] is false.

See also

- [traversalDescendants], which traverses all of the node's descendants, not just the immediate children.

### traversalDescendants
no setter
Returns all descendants which do not have the [skipTraversal] and do have the [canRequestFocus] flag set.

## 实例方法

### attach

```dart
FocusAttachment attach(
  BuildContext? context, {
  FocusOnKeyEventCallback? onKeyEvent,
  @Deprecated(
    'Use onKeyEvent instead. '
    'This feature was deprecated after v3.18.0-2.0.pre.',
  )
  FocusOnKeyCallback? onKey,
})
```

Called by the _host_ [StatefulWidget] to attach a [FocusNode] to the widget tree.

In order to attach a [FocusNode] to the widget tree, call [attach], typically from the [StatefulWidget]'s [State.initState] method.

If the focus node in the host widget is swapped out, the new node will need to be attached. [FocusAttachment.detach] should be called on the old node, and then [attach] called on the new node. This typically happens in the [State.didUpdateWidget] method.

To receive key events that focuses on this node, pass a listener to `onKeyEvent`.

### consumeKeyboardToken

```dart
bool consumeKeyboardToken()
```

Removes the keyboard token from this focus node if it has one.

This mechanism helps distinguish between an input control gaining focus by default and gaining focus as a result of an explicit user action.

When a focus node requests the focus (either via [FocusScopeNode.requestFocus] or [FocusScopeNode.autofocus]), the focus node receives a keyboard token if it does not already have one. Later, when the focus node becomes focused, the widget that manages the [TextInputConnection] should show the keyboard (i.e. call [TextInputConnection.show]) only if it successfully consumes the keyboard token from the focus node.

Returns true if this method successfully consumes the keyboard token.

### focusInDirection

```dart
bool focusInDirection(TraversalDirection direction)
```

Request to move the focus to the nearest focus node in the given direction, by calling the [FocusTraversalPolicy.inDirection] method.

Returns true if it successfully found a node and requested focus.

### nextFocus

```dart
bool nextFocus()
```

Request to move the focus to the next focus node, by calling the [FocusTraversalPolicy.next] method.

Returns true if it successfully found a node and requested focus.

### previousFocus

```dart
bool previousFocus()
```

Request to move the focus to the previous focus node, by calling the [FocusTraversalPolicy.previous] method.

Returns true if it successfully found a node and requested focus.

### requestFocus

```dart
void requestFocus([FocusNode? node])
```

Requests the primary focus for this node, or for a supplied [node], which will also give focus to its [ancestors].

If called without a node, request focus for this node. If the node hasn't been added to the focus tree yet, then defer the focus request until it is, allowing newly created widgets to request focus as soon as they are added.

If the given [node] is not yet a part of the focus tree, then this method will add the [node] as a child of this node before requesting focus.

If the given [node] is a [FocusScopeNode] and that focus scope node has a non-null [FocusScopeNode.focusedChild], then request the focus for the focused child. This process is recursive and continues until it encounters either a focus scope node with a null focused child or an ordinary (non-scope) [FocusNode] is found.

The node is notified that it has received the primary focus in a microtask, so notification may lag the request by up to one frame.

### unfocus

```dart
void unfocus({
  UnfocusDisposition disposition = UnfocusDisposition.scope,
})
```

Removes the focus on this node by moving the primary focus to another node.

This method removes focus from a node that has the primary focus, cancels any outstanding requests to focus it, while setting the primary focus to another node according to the `disposition`.

It is safe to call regardless of whether this node has ever requested focus or not. If this node doesn't have focus or primary focus, nothing happens.

The `disposition` argument determines which node will receive primary focus after this one loses it.

If `disposition` is set to [UnfocusDisposition.scope] (the default), then the previously focused node history of the enclosing scope will be cleared, and the primary focus will be moved to the nearest enclosing scope ancestor that is enabled for focus, ignoring the [FocusScopeNode.focusedChild] for that scope.

If `disposition` is set to [UnfocusDisposition.previouslyFocusedChild], then this node will be removed from the previously focused list in the [enclosingScope], and the focus will be moved to the previously focused node of the [enclosingScope], which (if it is a scope itself), will find its focused child, etc., until a leaf focus node is found. If there is no previously focused child, then the scope itself will receive focus, as if [UnfocusDisposition.scope] were specified.

If you want this node to lose focus and the focus to move to the next or previous node in the enclosing [FocusTraversalGroup], call [nextFocus] or [previousFocus] instead of calling [unfocus].

{@tool dartpad}
This example shows the difference between the different [UnfocusDisposition] values for [unfocus].

Try setting focus on the four text fields by selecting them, and then select "UNFOCUS" to see what happens when the current [FocusManager.primaryFocus] is unfocused.

Try pressing the TAB key after unfocusing to see what the next widget chosen is.

** See code in examples/api/lib/widgets/focus_manager/focus_node.unfocus.0.dart **
{@end-tool}

