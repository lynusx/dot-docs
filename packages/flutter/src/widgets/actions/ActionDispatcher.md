---
title: ActionDispatcher
slug: ActionDispatcher-class
---

An action dispatcher that invokes the actions given to it.

The [invokeAction] method on this class directly calls the [Action.invoke] method on the [Action] object.

For [ContextAction] actions, if no `context` is provided, the [BuildContext] of the [primaryFocus] is used instead.

See also:

- [ShortcutManager], that uses this class to invoke actions.
- [Shortcuts] widget, which defines key mappings to [Intent]s.
- [Actions] widget, which defines a mapping between a in [Intent] type and an [Action].

## 构造函数

### new

```dart
const ActionDispatcher()
```

Creates an action dispatcher that invokes actions directly.

## 实例方法

### invokeAction

```dart
Object? invokeAction(
  covariant Action<Intent> action,
  covariant Intent intent, [
  BuildContext? context,
])
```

Invokes the given `action`, passing it the given `intent`.

The action will be invoked with the given `context`, if given, but only if the action is a [ContextAction] subclass. If no `context` is given, and the action is a [ContextAction], then the context from the [primaryFocus] is used.

Returns the object returned from [Action.invoke].

The caller must receive a `true` result from [Action.isEnabled] before calling this function (or [ContextAction.isEnabled] with the same `context`, if the `action` is a [ContextAction]). This function will assert if the action is not enabled when called.

Consider using [invokeActionIfEnabled] to invoke the action conditionally based on whether it is enabled or not, without having to check first.

### invokeActionIfEnabled

```dart
(bool, Object?) invokeActionIfEnabled(
  covariant Action<Intent> action,
  covariant Intent intent, [
  BuildContext? context,
])
```

Invokes the given `action`, passing it the given `intent`, but only if the action is enabled.

The action will be invoked with the given `context`, if given, but only if the action is a [ContextAction] subclass. If no `context` is given, and the action is a [ContextAction], then the context from the [primaryFocus] is used.

The return value has two components. The first is a boolean indicating if the action was enabled (as per [Action.isEnabled]). If this is false, the second return value is null. Otherwise, the second return value is the object returned from [Action.invoke].

Consider using [invokeAction] if the enabled state of the action is not in question; this avoids calling [Action.isEnabled] redundantly.

