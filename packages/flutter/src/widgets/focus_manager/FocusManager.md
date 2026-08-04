---
title: FocusManager
slug: FocusManager-class
---

Manages the focus tree.

The focus tree is a separate, sparser, tree from the widget tree that maintains the hierarchical relationship between focusable widgets in the widget tree.

The focus manager is responsible for tracking which [FocusNode] has the primary input focus (the [primaryFocus]), holding the [FocusScopeNode] that is the root of the focus tree (the [rootScope]), and what the current [highlightMode] is. It also distributes [KeyEvent]s to the nodes in the focus tree.

The singleton [FocusManager] instance is held by the [WidgetsBinding] as [WidgetsBinding.focusManager], and can be conveniently accessed using the [FocusManager.instance] static accessor.

To find the [FocusNode] for a given [BuildContext], use [Focus.of]. To find the [FocusScopeNode] for a given [BuildContext], use [FocusScope.of].

If you would like notification whenever the [primaryFocus] changes, register a listener with [addListener]. When you no longer want to receive these events, as when your object is about to be disposed, you must unregister with [removeListener] to avoid memory leaks. Removing listeners is typically done in [State.dispose] on stateful widgets.

The [highlightMode] describes how focus highlights should be displayed on components in the UI. The [highlightMode] changes are notified separately via [addHighlightModeListener] and removed with [removeHighlightModeListener]. The highlight mode changes when the user switches from a mouse to a touch interface, or vice versa.

The widgets that are used to manage focus in the widget tree are:

- [Focus], a widget that manages a [FocusNode] in the focus tree so that the focus tree reflects changes in the widget hierarchy.
- [FocusScope], a widget that manages a [FocusScopeNode] in the focus tree, creating a new scope for restricting focus to a set of focus nodes.
- [FocusTraversalGroup], a widget that groups together nodes that should be traversed using an order described by a given [FocusTraversalPolicy].

See also:

- [FocusNode], which is a node in the focus tree that can receive focus.
- [FocusScopeNode], which is a node in the focus tree used to collect subtrees into groups and restrict focus to them.
- The [primaryFocus] global accessor, for convenient access from anywhere to the current focus manager state.

## 构造函数

### new

```dart
FocusManager()
```

Creates an object that manages the focus tree.

This constructor is rarely called directly. To access the [FocusManager], consider using the [FocusManager.instance] accessor instead (which gets it from the [WidgetsBinding] singleton).

This newly constructed focus manager does not have the necessary event handlers registered to allow it to manage focus. To register those event handlers, callers must call [registerGlobalHandlers]. See the documentation in that method for caveats to watch out for.

## 静态属性

### instance
no setter
Provides convenient access to the current [FocusManager] singleton from the [WidgetsBinding] instance.

## 实例属性

### highlightMode
no setter
Indicates the current interaction mode for focus highlights.

The value returned depends upon the [highlightStrategy] used, and possibly (depending on the value of [highlightStrategy]) the most recent interaction mode that they user used.

If [highlightMode] returns [FocusHighlightMode.touch], then widgets should not draw their focus highlight unless they perform text entry.

If [highlightMode] returns [FocusHighlightMode.traditional], then widgets should draw their focus highlight whenever they are focused.

### highlightStrategy
no setter
Sets the strategy by which [highlightMode] is determined.

If set to [FocusHighlightStrategy.automatic], then the highlight mode will change depending upon the interaction mode used last. For instance, if the last interaction was a touch interaction, then [highlightMode] will return [FocusHighlightMode.touch], and focus highlights will only appear on widgets that bring up a soft keyboard. If the last interaction was a non-touch interaction (hardware keyboard press, mouse click, etc.), then [highlightMode] will return [FocusHighlightMode.traditional], and focus highlights will appear on all widgets.

If set to [FocusHighlightStrategy.alwaysTouch] or [FocusHighlightStrategy.alwaysTraditional], then [highlightMode] will always return [FocusHighlightMode.touch] or [FocusHighlightMode.traditional], respectively, regardless of the last UI interaction type.

The initial value of [highlightMode] depends upon the value of [defaultTargetPlatform] and [MouseTracker.mouseIsConnected] of [RendererBinding.mouseTracker], making a guess about which interaction is most appropriate for the initial interaction mode.

Defaults to [FocusHighlightStrategy.automatic].

### primaryFocus
no setter
The node that currently has the primary focus.

### rootScope
The root [FocusScopeNode] in the focus tree.

This field is rarely used directly. To find the nearest [FocusScopeNode] for a given [FocusNode], call [FocusNode.nearestScope].

## 实例方法

### addEarlyKeyEventHandler

```dart
void addEarlyKeyEventHandler(OnKeyEventCallback handler)
```

{@template flutter.widgets.focus_manager.FocusManager.addEarlyKeyEventHandler}
Adds a key event handler to a set of handlers that are called before any key event handlers in the focus tree are called.

All of the handlers in the set will be called for every key event the [FocusManager] receives. If any one of the handlers returns [KeyEventResult.handled] or [KeyEventResult.skipRemainingHandlers], then none of the handlers in the focus tree will be called.

If handlers are added while the existing callbacks are being invoked, they will not be called until the next key event occurs.

See also:

- [removeEarlyKeyEventHandler], which removes handlers added by this function.
- [addLateKeyEventHandler], which is a similar mechanism for adding handlers that are invoked after the focus tree has had a chance to handle an event.
{@endtemplate}

### addHighlightModeListener

```dart
void addHighlightModeListener(
  ValueChanged<FocusHighlightMode> listener,
)
```

Register a closure to be called when the [FocusManager] notifies its listeners that the value of [highlightMode] has changed.

### addLateKeyEventHandler

```dart
void addLateKeyEventHandler(OnKeyEventCallback handler)
```

{@template flutter.widgets.focus_manager.FocusManager.addLateKeyEventHandler}
Adds a key event handler to a set of handlers that are called if none of the key event handlers in the focus tree handle the event.

If the event reaches the root of the focus tree without being handled, then all of the handlers in the set will be called. If any of them returns [KeyEventResult.handled] or [KeyEventResult.skipRemainingHandlers], then event propagation to the platform will be stopped.

If handlers are added while the existing callbacks are being invoked, they will not be called until the next key event is not handled by the focus tree.

See also:

- [removeLateKeyEventHandler], which removes handlers added by this function.
- [addEarlyKeyEventHandler], which is a similar mechanism for adding handlers that are invoked before the focus tree has had a chance to handle an event.
{@endtemplate}

### applyFocusChangesIfNeeded

```dart
void applyFocusChangesIfNeeded()
```

Applies any pending focus changes and notifies listeners that the focus has changed.

Must not be called during the build phase. This method is meant to be called in a post-frame callback or microtask when the pending focus changes need to be resolved before something else occurs.

It can't be called during the build phase because not all listeners are safe to be called with an update during a build.

Typically, this is called automatically by the [FocusManager], but sometimes it is necessary to ensure that no focus changes are pending before executing an action. For example, the [MenuAnchor] class uses this to make sure that the previous focus has been restored before executing a menu callback when a menu item is selected.

It is safe to call this if no focus changes are pending.

### listenToApplicationLifecycleChangesIfSupported

```dart
void listenToApplicationLifecycleChangesIfSupported()
```

Enables this [FocusManager] to listen to changes of the application lifecycle if it does not already have an application lifecycle listener active, and the app isn't running on a native mobile platform.

Typically, the application lifecycle listener for this [FocusManager] is setup at construction, but sometimes it is necessary to manually initialize it when the [FocusManager] does not have the relevant platform context in [defaultTargetPlatform] at the time of construction. This can happen in a test environment where the [BuildOwner] which initializes its own [FocusManager], may not have the accurate platform context during its initialization. In this case it is necessary for the test framework to call this method after it has set up the test variant for a given test, so the [FocusManager] can accurately listen to application lifecycle changes, if supported.

### registerGlobalHandlers

```dart
void registerGlobalHandlers()
```

Registers global input event handlers that are needed to manage focus.

This calls the [HardwareKeyboard.addHandler] on the shared instance of [HardwareKeyboard] and adds a route to the global entry in the gesture routing table. As such, only one [FocusManager] instance should register its global handlers.

When this focus manager is no longer needed, calling [dispose] on it will unregister these handlers.

### removeEarlyKeyEventHandler

```dart
void removeEarlyKeyEventHandler(OnKeyEventCallback handler)
```

{@template flutter.widgets.focus_manager.FocusManager.removeEarlyKeyEventHandler}
Removes a key handler added by calling [addEarlyKeyEventHandler].

If handlers are removed while the existing callbacks are being invoked, they will continue to be called until the next key event is received.

See also:

- [addEarlyKeyEventHandler], which adds the handlers removed by this function.
{@endtemplate}

### removeHighlightModeListener

```dart
void removeHighlightModeListener(
  ValueChanged<FocusHighlightMode> listener,
)
```

Remove a previously registered closure from the list of closures that the [FocusManager] notifies.

### removeLateKeyEventHandler

```dart
void removeLateKeyEventHandler(OnKeyEventCallback handler)
```

{@template flutter.widgets.focus_manager.FocusManager.removeLateKeyEventHandler}
Removes a key handler added by calling [addLateKeyEventHandler].

If handlers are removed while the existing callbacks are being invoked, they will continue to be called until the next key event is received.

See also:

- [addLateKeyEventHandler], which adds the handlers removed by this function.
{@endtemplate}

