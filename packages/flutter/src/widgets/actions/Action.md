---
title: Action
slug: Action-class
---

Base class for an action or command to be performed.

{@youtube 560 315 https://www.youtube.com/watch?v=XawP1i314WM}

[Action]s are typically invoked as a result of a user action. For example, the [Shortcuts] widget will map a keyboard shortcut into an [Intent], which is given to an [ActionDispatcher] to map the [Intent] to an [Action] and invoke it.

The [ActionDispatcher] can invoke an [Action] on the primary focus, or without regard for focus.

### Action Overriding

When using a leaf widget to build a more specialized widget, it's sometimes desirable to change the default handling of an [Intent] defined in the leaf widget. For instance, [TextField]'s [SelectAllTextIntent] by default selects the text it currently contains, but in a US phone number widget that consists of 3 different [TextField]s (area code, prefix and line number), [SelectAllTextIntent] should instead select the text within all 3 [TextField]s.

An overridable [Action] is a special kind of [Action] created using the [Action.overridable] constructor. It has access to a default [Action], and a nullable override [Action]. It has the same behavior as its override if that exists, and mirrors the behavior of its `defaultAction` otherwise.

The [Action.overridable] constructor creates overridable [Action]s that use a [BuildContext] to find a suitable override in its ancestor [Actions] widget. This can be used to provide a default implementation when creating a general purpose leaf widget, and later override it when building a more specialized widget using that leaf widget. Using the [TextField] example above, the [TextField] widget uses an overridable [Action] to provide a sensible default for [SelectAllTextIntent], while still allowing app developers to change that if they add an ancestor [Actions] widget that maps [SelectAllTextIntent] to a different [Action].

See the article on [Using Actions and Shortcuts](https://flutter.dev/to/actions-shortcuts) for a detailed explanation.

See also:

- [Shortcuts], which is a widget that contains a key map, in which it looks up key combinations in order to invoke actions.
- [Actions], which is a widget that defines a map of [Intent] to [Action] and allows redefining of actions for its descendants.
- [ActionDispatcher], a class that takes an [Action] and invokes it, passing a given [Intent].
- [Action.overridable] for an example on how to make an [Action] overridable.

## 构造函数

### new

```dart
Action()
```

Creates an [Action].

### overridable

```dart
Action.overridable({
  required Action<T> defaultAction,
  required BuildContext context,
})
```

Creates an [Action] that allows itself to be overridden by the closest ancestor [Action] in the given [context] that handles the same [Intent], if one exists.

When invoked, the resulting [Action] tries to find the closest [Action] in the given `context` that handles the same type of [Intent] as the `defaultAction`, then calls its [Action.invoke] method. When no override [Action]s can be found, it invokes the `defaultAction`.

An overridable action delegates everything to its override if one exists, and has the same behavior as its `defaultAction` otherwise. For this reason, the override has full control over whether and how an [Intent] should be handled, or a key event should be consumed. An override [Action]'s [callingAction] property will be set to the [Action] it currently overrides, giving it access to the default behavior. See the [callingAction] property for an example.

The `context` argument is the [BuildContext] to find the override with. It is typically a [BuildContext] above the [Actions] widget that contains this overridable [Action].

The `defaultAction` argument is the [Action] to be invoked where there's no ancestor [Action]s can't be found in `context` that handle the same type of [Intent].

This is useful for providing a set of default [Action]s in a leaf widget to allow further overriding, or to allow the [Intent] to propagate to parent widgets that also support this [Intent].

{@tool dartpad}
This sample shows how to implement a rudimentary `CopyableText` widget that responds to Ctrl-C by copying its own content to the clipboard.

if `CopyableText` is to be provided in a package, developers using the widget may want to change how copying is handled. As the author of the package, you can enable that by making the corresponding [Action] overridable. In the second part of the code sample, three `CopyableText` widgets are used to build a verification code widget which overrides the "copy" action by copying the combined numbers from all three `CopyableText` widgets.

** See code in examples/api/lib/widgets/actions/action.action_overridable.0.dart **
{@end-tool}

## 实例属性

### callingAction
no setter
The [Action] overridden by this [Action].

The [Action.overridable] constructor creates an overridable [Action] that allows itself to be overridden by the closest ancestor [Action], and falls back to its own `defaultAction` when no overrides can be found. When an override is present, an overridable [Action] forwards all incoming method calls to the override, and allows the override to access the `defaultAction` via its [callingAction] property.

Before forwarding the call to the override, the overridable [Action] is responsible for setting [callingAction] to its `defaultAction`, which is already taken care of by the overridable [Action] created using [Action.overridable].

This property is only non-null when this [Action] is an override of the [callingAction], and is currently being invoked from [callingAction].

Invoking [callingAction]'s methods, or accessing its properties, is allowed and does not introduce infinite loops or infinite recursions.

{@tool snippet}
An example `Action` that handles [PasteTextIntent] but has mostly the same behavior as the overridable action. It's OK to call `callingAction?.isActionEnabled` in the implementation of this `Action`.

```dart
class MyPasteAction extends Action<PasteTextIntent> {
  @override
  Object? invoke(PasteTextIntent intent) {
    print(intent);
    return callingAction?.invoke(intent);
  }

  @override
  bool get isActionEnabled => callingAction?.isActionEnabled ?? false;

  @override
  bool consumesKey(PasteTextIntent intent) => callingAction?.consumesKey(intent) ?? false;
}
```
{@end-tool}

### intentType
no setter
Gets the type of intent this action responds to.

### isActionEnabled
no setter
Whether this [Action] is inherently enabled.

If [isActionEnabled] is false, then this [Action] is disabled for any given [Intent]. If the enabled state changes, overriding subclasses must call [notifyActionListeners] to notify any listeners of the change.

In the case of an overridable `Action`, accessing this property creates an dependency on the overridable `Action`s `lookupContext`.

## 实例方法

### addActionListener

```dart
void addActionListener(ActionListenerCallback listener)
```

Register a callback to listen for changes to the state of this action.

If you call this, you must call [removeActionListener] a matching number of times, or memory leaks will occur. To help manage this and avoid memory leaks, use of the [ActionListener] widget to register and unregister your listener appropriately is highly recommended.

{@template flutter.widgets.Action.addActionListener}
If a listener had been added twice, and is removed once during an iteration (i.e. in response to a notification), it will still be called again. If, on the other hand, it is removed as many times as it was registered, then it will no longer be called. This odd behavior is the result of the [Action] not being able to determine which listener is being removed, since they are identical, and therefore conservatively still calling all the listeners when it knows that any are still registered.

This surprising behavior can be unexpectedly observed when registering a listener on two separate objects which are both forwarding all registrations to a common upstream object.
{@endtemplate}

### consumesKey

```dart
bool consumesKey(T intent)
```

Indicates whether this action should treat key events mapped to this action as being "handled" when it is invoked via the key event.

If the key is handled, then no other key event handlers in the focus chain will receive the event.

If the key event is not handled, it will be passed back to the engine, and continue to be processed there, allowing text fields and non-Flutter widgets to receive the key event.

The default implementation returns true.

### invoke

```dart
Object? invoke(T intent)
```

Called when the action is to be performed.

This is called by the [ActionDispatcher] when an action is invoked via [Actions.invoke], or when an action is invoked using [ActionDispatcher.invokeAction] directly.

This method is only meant to be invoked by an [ActionDispatcher], or by its subclasses, and only when [isEnabled] is true.

When overriding this method, the returned value can be any [Object], but changing the return type of the override to match the type of the returned value provides more type safety.

For instance, if an override of [invoke] returned an `int`, then it might be defined like so:

```dart
class IncrementIntent extends Intent {
  const IncrementIntent({required this.index});

  final int index;
}

class MyIncrementAction extends Action<IncrementIntent> {
  @override
  int invoke(IncrementIntent intent) {
    return intent.index + 1;
  }
}
```

To receive the result of invoking an action, it must be invoked using [Actions.invoke], or by invoking it using an [ActionDispatcher]. An action invoked via a [Shortcuts] widget will have its return value ignored.

If the action's behavior depends on a [BuildContext], subclass [ContextAction] instead of [Action].

### isEnabled

```dart
bool isEnabled(T intent)
```

Returns true if the action is enabled and is ready to be invoked.

This will be called by the [ActionDispatcher] before attempting to invoke the action.

If the action's enable state depends on a [BuildContext], subclass [ContextAction] instead of [Action].

### notifyActionListeners

```dart
void notifyActionListeners()
```

Call all the registered listeners.

Subclasses should call this method whenever the object changes, to notify any clients the object may have changed. Listeners that are added during this iteration will not be visited. Listeners that are removed during this iteration will not be visited after they are removed.

Exceptions thrown by listeners will be caught and reported using [FlutterError.reportError].

Surprising behavior can result when reentrantly removing a listener (i.e. in response to a notification) that has been registered multiple times. See the discussion at [removeActionListener].

### removeActionListener

```dart
void removeActionListener(ActionListenerCallback listener)
```

Remove a previously registered closure from the list of closures that are notified when the object changes.

If the given listener is not registered, the call is ignored.

If you call [addActionListener], you must call this method a matching number of times, or memory leaks will occur. To help manage this and avoid memory leaks, use of the [ActionListener] widget to register and unregister your listener appropriately is highly recommended.

{@macro flutter.widgets.Action.addActionListener}

### toKeyEventResult

```dart
KeyEventResult toKeyEventResult(
  T intent,
  covariant Object? invokeResult,
)
```

Converts the result of [invoke] of this action to a [KeyEventResult].

This is typically used when the action is invoked in response to a keyboard shortcut.

The [invokeResult] argument is the value returned by the [invoke] method.

By default, calls [consumesKey] and converts the returned boolean to [KeyEventResult.handled] if it's true, and [KeyEventResult.skipRemainingHandlers] if it's false.

Concrete implementations may refine the type of [invokeResult], since they know the type returned by [invoke].

