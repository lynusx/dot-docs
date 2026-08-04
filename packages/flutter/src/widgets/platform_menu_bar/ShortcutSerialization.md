---
title: ShortcutSerialization
slug: ShortcutSerialization-class
---

A class used by [MenuSerializableShortcut] to describe the shortcut for serialization to send to the platform for rendering a [PlatformMenuBar].

See also:

- [PlatformMenuBar], a widget that defines a menu bar for the platform to render natively.
- [MenuSerializableShortcut], a mixin allowing a [ShortcutActivator] to provide data for serialization of the shortcut for sending to the platform.

## 构造函数

### character

```dart
ShortcutSerialization.character(
  String character, {
  bool alt = false,
  bool control = false,
  bool meta = false,
})
```

Creates a [ShortcutSerialization] representing a single character.

This is used by a [CharacterActivator] to serialize itself.

### modifier

```dart
ShortcutSerialization.modifier(
  LogicalKeyboardKey trigger, {
  bool alt = false,
  bool control = false,
  bool meta = false,
  bool shift = false,
})
```

Creates a [ShortcutSerialization] representing a specific [LogicalKeyboardKey] and modifiers.

This is used by a [SingleActivator] to serialize itself.

## 实例属性

### alt
no setter
If this shortcut has a [trigger], this indicates whether or not the alt modifier needs to be down or not.

### character
no setter
The character that triggers this shortcut, if any.

### control
no setter
If this shortcut has a [trigger], this indicates whether or not the control modifier needs to be down or not.

### meta
no setter
If this shortcut has a [trigger], this indicates whether or not the meta (also known as the Windows or Command key) modifier needs to be down or not.

### shift
no setter
If this shortcut has a [trigger], this indicates whether or not the shift modifier needs to be down or not.

### trigger
no setter
The keyboard key that triggers this shortcut, if any.

## 实例方法

### toChannelRepresentation

```dart
Map<String, Object?> toChannelRepresentation()
```

Converts the internal representation to the format needed for a [PlatformMenuItem] to include it in its serialized form for sending to the platform.

