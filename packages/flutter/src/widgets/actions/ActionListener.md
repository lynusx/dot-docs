---
title: ActionListener
slug: ActionListener-class
---

A helper widget for making sure that listeners on an action are removed properly.

Listeners on the [Action] class must have their listener callbacks removed with [Action.removeActionListener] when the listener is disposed of. This widget helps with that, by providing a lifetime for the connection between the [listener] and the [Action], and by handling the adding and removing of the [listener] at the right points in the widget lifecycle.

If you listen to an [Action] widget in a widget hierarchy, you should use this widget. If you are using an [Action] outside of a widget context, then you must call removeListener yourself.

{@tool dartpad}
This example shows how ActionListener handles adding and removing of the [listener] in the widget lifecycle.

** See code in examples/api/lib/widgets/actions/action_listener.0.dart **
{@end-tool}

## 构造函数

### new

```dart
const ActionListener({
  Key? key,
  required ActionListenerCallback listener,
  required Action<Intent> action,
  required Widget child,
})
```

Create a const [ActionListener].

## 实例属性

### action
The [Action] that the callback will be registered with.

### child
{@macro flutter.widgets.ProxyWidget.child}

### listener
The [ActionListenerCallback] callback to register with the [action].

