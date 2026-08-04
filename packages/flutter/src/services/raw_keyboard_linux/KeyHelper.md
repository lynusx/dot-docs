---
title: KeyHelper
slug: KeyHelper-class
---

Abstract class for window-specific key mappings.

Given that there might be multiple window toolkit implementations (GLFW, GTK, QT, etc), this creates a common interface for each of the different toolkits.

This class is deprecated and will be removed. Platform specific key event data will no longer be available. See [KeyEvent] for what is available.

## 构造函数

### new

```dart
KeyHelper(String toolkit)
```

Create a KeyHelper implementation depending on the given toolkit.

## 实例属性

### debugToolkit
no setter
Returns the name for the toolkit.

This is used in debug mode to generate readable string.

### platformPlane
no setter
The platform plane mask value of this platform.

## 实例方法

### getModifierSide

```dart
KeyboardSide getModifierSide(ModifierKey key)
```

Returns a [KeyboardSide] enum value that describes which side or sides of the given keyboard modifier key were pressed at the time of this event.

### isModifierPressed

```dart
bool isModifierPressed(
  ModifierKey key,
  int modifiers, {
  KeyboardSide side = KeyboardSide.any,
  required int keyCode,
  required bool isDown,
})
```

Returns true if the given [ModifierKey] was pressed at the time of this event.

### logicalKey

```dart
LogicalKeyboardKey? logicalKey(int keyCode)
```

The logical key from the specific key code mapping.

### numpadKey

```dart
LogicalKeyboardKey? numpadKey(int keyCode)
```

The numpad key from the specific key code mapping.

