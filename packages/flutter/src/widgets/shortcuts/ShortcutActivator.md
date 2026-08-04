---
title: ShortcutActivator
slug: ShortcutActivator-class
---

An interface to define the keyboard key combination to trigger a shortcut.

[ShortcutActivator]s are used by [Shortcuts] widgets, and are mapped to [Intent]s, the intended behavior that the key combination should trigger. When a [Shortcuts] widget receives a key event, its [ShortcutManager] looks up the first matching [ShortcutActivator], and signals the corresponding [Intent], which might trigger an action as defined by a hierarchy of [Actions] widgets. For a detailed introduction on the mechanism and use of the shortcut-action system, see [Actions].

The matching [ShortcutActivator] is looked up in the following way:

- Find the registered [ShortcutActivator]s whose [triggers] contain the incoming event.
- Of the previous list, finds the first activator whose [accepts] returns true in the order of insertion.

See also:

- [SingleActivator], an implementation that represents a single key combined with modifiers (control, shift, alt, meta).
- [CharacterActivator], an implementation that represents key combinations that result in the specified character, such as question mark.
- [LogicalKeySet], an implementation that requires one or more [LogicalKeyboardKey]s to be pressed at the same time. Prefer [SingleActivator] when possible.

## 构造函数

### new

```dart
const ShortcutActivator()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 静态方法

### isActivatedBy

```dart
bool isActivatedBy(ShortcutActivator activator, KeyEvent event)
```

Returns true if the event and current [HardwareKeyboard] state would cause this [ShortcutActivator] to be activated.

## 实例属性

### triggers
no setter
An optional property to provide all the keys that might be the final event to trigger this shortcut.

For example, for `Ctrl-A`, [LogicalKeyboardKey.keyA] is the only trigger, while [LogicalKeyboardKey.control] is not, because the shortcut should only work by pressing KeyA *after* Ctrl, but not before. For `Ctrl-A-E`, on the other hand, both KeyA and KeyE should be triggers, since either of them is allowed to trigger.

If provided, trigger keys can be used as a first-pass filter for incoming events in order to optimize lookups, as [Intent]s are stored in a [Map] and indexed by trigger keys. It is up to the individual implementers of this interface to decide if they ignore triggers or not.

Subclasses should make sure that the return value of this method does not change throughout the lifespan of this object.

This method might also return null, which means this activator declares all keys as trigger keys. Activators whose [triggers] return null will be tested with [accepts] on every event. Since this becomes a linear search, and having too many might impact performance, it is preferred to return non-null [triggers] whenever possible.

## 实例方法

### accepts

```dart
bool accepts(KeyEvent event, HardwareKeyboard state)
```

Whether the triggering `event` and the keyboard `state` at the time of the event meet required conditions, providing that the event is a triggering event.

For example, for `Ctrl-A`, it has to check if the event is a [KeyDownEvent], if either side of the Ctrl key is pressed, and none of the Shift keys, Alt keys, or Meta keys are pressed; it doesn't have to check if KeyA is pressed, since it's already guaranteed.

As a possible performance improvement, implementers of this function are encouraged (but not required) to check the [triggers] member, if it is non-null, to see if it contains the event's logical key before doing more complicated work.

This method must not cause any side effects for the `state`. Typically this is only used to query whether [HardwareKeyboard.logicalKeysPressed] contains a key.

See also:

- [LogicalKeyboardKey.collapseSynonyms], which helps deciding whether a modifier key is pressed when the side variation is not important.

### debugDescribeKeys

```dart
String debugDescribeKeys()
```

Returns a description of the key set that is short and readable.

Intended to be used in debug mode for logging purposes.

