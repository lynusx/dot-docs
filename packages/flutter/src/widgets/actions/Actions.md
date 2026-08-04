---
title: Actions
slug: Actions-class
---

A widget that maps [Intent]s to [Action]s to be used by its descendants when invoking an [Action].

{@youtube 560 315 https://www.youtube.com/watch?v=XawP1i314WM}

Actions are typically invoked using [Shortcuts]. They can also be invoked using [Actions.invoke] on a context containing an ambient [Actions] widget.

{@tool dartpad}
This example creates a custom [Action] subclass `ModifyAction` for modifying a model, and another, `SaveAction` for saving it.

This example demonstrates passing arguments to the [Intent] to be carried to the [Action]. Actions can get data either from their own construction (like the `model` in this example), or from the intent passed to them when invoked (like the increment `amount` in this example).

This example also demonstrates how to use Intents to limit a widget's dependencies on its surroundings. The `SaveButton` widget defined in this example can invoke actions defined in its ancestor widgets, which can be customized to match the part of the widget tree that it is in. It doesn't need to know about the `SaveAction` class, only the `SaveIntent`, and it only needs to know about a value notifier, not the entire model.

** See code in examples/api/lib/widgets/actions/actions.0.dart **
{@end-tool}

See also:

- [Shortcuts], a widget used to bind key combinations to [Intent]s.
- [Intent], a class that contains configuration information for running an [Action].
- [Action], a class for containing and defining an invocation of a user action.
- [ActionDispatcher], the object that this widget uses to manage actions.

## 构造函数

### new

```dart
const Actions({
  Key? key,
  ActionDispatcher? dispatcher,
  required Map<Type, Action<Intent>> actions,
  required Widget child,
})
```

Creates an [Actions] widget.

## 静态方法

### find

```dart
Action<T> find(BuildContext context, {T? intent})
```

Finds the [Action] bound to the given intent type `T` in the given `context`.

Creates a dependency on the [Actions] widget that maps the bound action so that if the actions change, the context will be rebuilt and find the updated action.

The optional `intent` argument supplies the type of the intent to look for if the concrete type of the intent sought isn't available. If not supplied, then `T` is used.

If no [Actions] widget surrounds the given context, this function will assert in debug mode, and throw an exception in release mode.

{@macro flutter.widgets.actions.findLimitations}

See also:

- [maybeFind], which is similar to this function, but will return null if no [Actions] ancestor is found.

### handler

```dart
VoidCallback? handler(BuildContext context, T intent)
```

Returns a [VoidCallback] handler that invokes the bound action for the given `intent` if the action is enabled, and returns null if the action is not enabled, or no matching action is found.

This is intended to be used in widgets which have something similar to an `onTap` handler, which takes a `VoidCallback`, and can be set to the result of calling this function.

Creates a dependency on the [Actions] widget that maps the bound action so that if the actions change, the context will be rebuilt and find the updated action.

The value returned from the [Action.invoke] method is discarded when the returned callback is called. If the return value is needed, consider using [Actions.invoke] instead.

### invoke

```dart
Object? invoke(BuildContext context, T intent)
```

Invokes the action associated with the given [Intent] using the [Actions] widget that most tightly encloses the given [BuildContext].

This method returns the result of invoking the action's [Action.invoke] method.

If the given `intent` doesn't map to an action, then it will look to the next ancestor [Actions] widget in the hierarchy until it reaches the root.

This method will throw an exception if no ambient [Actions] widget is found, or when a suitable [Action] is found but it returns false for [Action.isEnabled].

### maybeFind

```dart
Action<T>? maybeFind(BuildContext context, {T? intent})
```

Finds the [Action] bound to the given intent type `T` in the given `context`.

Creates a dependency on the [Actions] widget that maps the bound action so that if the actions change, the context will be rebuilt and find the updated action.

The optional `intent` argument supplies the type of the intent to look for if the concrete type of the intent sought isn't available. If not supplied, then `T` is used.

If no [Actions] widget surrounds the given context, this function will return null.

{@template flutter.widgets.actions.findLimitations}
## Limitations:

It is strongly recommended that callers explicitly set the type parameter to `Intent` when the `intent` parameter is not null:

```dart
Actions.find<Intent>(context, intent: intent); // GOOD
Actions.find(context, intent: intent); // BAD
```

If the type parameter is not set to `Intent` when the `intent` parameter is not null, this method might be unable to return a perfectly capable `Action`. For instance, this method cannot return an `Action<Intent>` - an action that can be bound to any intent - unless `T` is exactly `Intent`. This will trigger assertions in debug mode.
{@endtemplate}

See also:

- [find], which is similar to this function, but will throw if no [Actions] ancestor is found.

### maybeInvoke

```dart
Object? maybeInvoke(BuildContext context, T intent)
```

Invokes the action associated with the given [Intent] using the [Actions] widget that most tightly encloses the given [BuildContext].

This method returns the result of invoking the action's [Action.invoke] method. If no action mapping was found for the specified intent, or if the first action found was disabled, or the action itself returns null from [Action.invoke], then this method returns null.

If the given `intent` doesn't map to an action, then it will look to the next ancestor [Actions] widget in the hierarchy until it reaches the root. If a suitable [Action] is found but its [Action.isEnabled] returns false, the search will stop and this method will return null.

### of

```dart
ActionDispatcher of(BuildContext context)
```

Returns the [ActionDispatcher] associated with the [Actions] widget that most tightly encloses the given [BuildContext].

Will return a newly created [ActionDispatcher] if no ambient [Actions] widget is found.

## 实例属性

### actions
{@template flutter.widgets.actions.actions}
A map of [Intent] keys to [Action<Intent>] objects that defines which actions this widget knows about.

For performance reasons, it is recommended that a pre-built map is passed in here (e.g. a final variable from your widget class) instead of defining it inline in the build function.
{@endtemplate}

### child
{@macro flutter.widgets.ProxyWidget.child}

### dispatcher
The [ActionDispatcher] object that invokes actions.

This is what is returned from [Actions.of], and used by [Actions.invoke].

If this [dispatcher] is null, then [Actions.of] and [Actions.invoke] will look up the tree until they find an Actions widget that has a dispatcher set. If no such widget is found, then they will return/use a default-constructed [ActionDispatcher].

