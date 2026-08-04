---
title: CallbackAction
slug: CallbackAction-class
---

An [Action] that takes a callback in order to configure it without having to create an explicit [Action] subclass just to call a callback.

See also:

- [Shortcuts], which is a widget that contains a key map, in which it looks up key combinations in order to invoke actions.
- [Actions], which is a widget that defines a map of [Intent] to [Action] and allows redefining of actions for its descendants.
- [ActionDispatcher], a class that takes an [Action] and invokes it using a [FocusNode] for context.

## 构造函数

### new

```dart
CallbackAction({required OnInvokeCallback<T> onInvoke})
```

A constructor for a [CallbackAction].

The given callback is used as the implementation of [invoke].

## 实例属性

### onInvoke
The callback to be called when invoked.

This is effectively the implementation of [invoke].

