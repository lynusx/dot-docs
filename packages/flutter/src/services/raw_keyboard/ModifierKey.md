---
title: ModifierKey
slug: ModifierKey-enum
---

An enum describing the type of modifier key that is being pressed.

This enum is deprecated and will be removed. There is no direct substitute planned, since this enum will no longer be necessary once [RawKeyEvent] and associated APIs are removed.

See also:

- [RawKeyEventData.isModifierPressed], which accepts this enum as an argument.

## 枚举值

### controlModifier
The CTRL modifier key.

Typically, there are two of these.

### shiftModifier
The SHIFT modifier key.

Typically, there are two of these.

### altModifier
The ALT modifier key.

Typically, there are two of these.

### metaModifier
The META modifier key.

Typically, there are two of these. This is, for example, the Windows key on Windows (⊞), the Command (⌘) key on macOS and iOS, and the Search (🔍) key on Android.

### capsLockModifier
The CAPS LOCK modifier key.

Typically, there is one of these. Only shown as "pressed" when the caps lock is on, so on a key up when the mode is turned on, on each key press when it's enabled, and on a key down when it is turned off.

### numLockModifier
The NUM LOCK modifier key.

Typically, there is one of these. Only shown as "pressed" when the num lock is on, so on a key up when the mode is turned on, on each key press when it's enabled, and on a key down when it is turned off.

### scrollLockModifier
The SCROLL LOCK modifier key.

Typically, there is one of these. Only shown as "pressed" when the scroll lock is on, so on a key up when the mode is turned on, on each key press when it's enabled, and on a key down when it is turned off.

### functionModifier
The FUNCTION (Fn) modifier key.

Typically, there is one of these.

### symbolModifier
The SYMBOL modifier key.

Typically, there is one of these.

