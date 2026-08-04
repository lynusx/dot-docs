---
title: DoNothingAction
slug: DoNothingAction-class
---

An [Action] that doesn't perform any action when invoked.

Attaching a [DoNothingAction] to an [Actions.actions] mapping is a way to disable an action defined by a widget higher in the widget hierarchy.

If [consumesKey] returns false, then not only will this action do nothing, but it will stop the propagation of the key event used to trigger it to other widgets in the focus chain and tell the embedding that the key wasn't handled, allowing text input fields or other non-Flutter elements to receive that key event. The return value of [consumesKey] can be set via the `consumesKey` argument to the constructor.

This action can be bound to any [Intent].

See also:
- [DoNothingIntent], which is an intent that can be bound to a [KeySet] in a [Shortcuts] widget to do nothing.
- [DoNothingAndStopPropagationIntent], which is an intent that can be bound to a [KeySet] in a [Shortcuts] widget to do nothing and also stop key event propagation to other key handlers in the focus chain.

## 构造函数

### new

```dart
DoNothingAction({bool consumesKey = true})
```

Creates a [DoNothingAction].

The optional [consumesKey] argument defaults to true.

