---
title: Intent
slug: Intent-class
---

An abstract class representing a particular configuration of an [Action].

This class is what the [Shortcuts.shortcuts] map has as values, and is used by an [ActionDispatcher] to look up an action and invoke it, giving it this object to extract configuration information from.

See also:

- [Shortcuts], a widget used to bind key combinations to [Intent]s.
- [Actions], a widget used to map [Intent]s to [Action]s.
- [Actions.invoke], which invokes the action associated with a specified [Intent] using the [Actions] widget that most tightly encloses the given [BuildContext].

## 构造函数

### new

```dart
const Intent()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 静态属性

### doNothing
An intent that is mapped to a [DoNothingAction], which, as the name implies, does nothing.

This Intent is mapped to an action in the [WidgetsApp] that does nothing, so that it can be bound to a key in a [Shortcuts] widget in order to disable a key binding made above it in the hierarchy.

