---
title: RawKeyEventDataFuchsia
slug: RawKeyEventDataFuchsia-class
---

Platform-specific key event data for Fuchsia.

This class is deprecated and will be removed. Platform specific key event data will no longer be available. See [KeyEvent] for what is available.

This object contains information about key events obtained from Fuchsia's `KeyData` interface.

See also:

- [RawKeyboard], which uses this interface to expose key data.

## 构造函数

### new

```dart
const RawKeyEventDataFuchsia({
  int hidUsage = 0,
  int codePoint = 0,
  int modifiers = 0,
})
```

Creates a key event data structure specific for Fuchsia.

## 静态属性

### modifierAlt
This mask is used to check the [modifiers] field to test whether one of the ALT modifier keys is pressed.

Use this value if you need to decode the [modifiers] field yourself, but it's much easier to use [isModifierPressed] if you just want to know if a modifier is pressed.

### modifierCapsLock
This mask is used to check the [modifiers] field to test whether the CAPS LOCK modifier key is on.

Use this value if you need to decode the [modifiers] field yourself, but it's much easier to use [isModifierPressed] if you just want to know if a modifier is pressed.

### modifierControl
This mask is used to check the [modifiers] field to test whether one of the CTRL modifier keys is pressed.

Use this value if you need to decode the [modifiers] field yourself, but it's much easier to use [isModifierPressed] if you just want to know if a modifier is pressed.

### modifierLeftAlt
This mask is used to check the [modifiers] field to test whether the left ALT modifier key is pressed.

Use this value if you need to decode the [modifiers] field yourself, but it's much easier to use [isModifierPressed] if you just want to know if a modifier is pressed.

### modifierLeftControl
This mask is used to check the [modifiers] field to test whether the left CTRL modifier key is pressed.

Use this value if you need to decode the [modifiers] field yourself, but it's much easier to use [isModifierPressed] if you just want to know if a modifier is pressed.

### modifierLeftMeta
This mask is used to check the [modifiers] field to test whether the left META modifier key is pressed.

Use this value if you need to decode the [modifiers] field yourself, but it's much easier to use [isModifierPressed] if you just want to know if a modifier is pressed.

### modifierLeftShift
This mask is used to check the [modifiers] field to test whether the left SHIFT modifier key is pressed.

Use this value if you need to decode the [modifiers] field yourself, but it's much easier to use [isModifierPressed] if you just want to know if a modifier is pressed.

### modifierMeta
This mask is used to check the [modifiers] field to test whether one of the META modifier keys is pressed.

Use this value if you need to decode the [modifiers] field yourself, but it's much easier to use [isModifierPressed] if you just want to know if a modifier is pressed.

### modifierNone
The [modifiers] field indicates that no modifier keys are pressed if it equals this value.

Use this value if you need to decode the [modifiers] field yourself, but it's much easier to use [isModifierPressed] if you just want to know if a modifier is pressed.

### modifierRightAlt
This mask is used to check the [modifiers] field to test whether the right ALT modifier key is pressed.

Use this value if you need to decode the [modifiers] field yourself, but it's much easier to use [isModifierPressed] if you just want to know if a modifier is pressed.

### modifierRightControl
This mask is used to check the [modifiers] field to test whether the right CTRL modifier key is pressed.

Use this value if you need to decode the [modifiers] field yourself, but it's much easier to use [isModifierPressed] if you just want to know if a modifier is pressed.

### modifierRightMeta
This mask is used to check the [modifiers] field to test whether the right META modifier key is pressed.

Use this value if you need to decode the [modifiers] field yourself, but it's much easier to use [isModifierPressed] if you just want to know if a modifier is pressed.

### modifierRightShift
This mask is used to check the [modifiers] field to test whether the right SHIFT modifier key is pressed.

Use this value if you need to decode the [modifiers] field yourself, but it's much easier to use [isModifierPressed] if you just want to know if a modifier is pressed.

### modifierShift
This mask is used to check the [modifiers] field to test whether one of the SHIFT modifier keys is pressed.

Use this value if you need to decode the [modifiers] field yourself, but it's much easier to use [isModifierPressed] if you just want to know if a modifier is pressed.

## 实例属性

### codePoint
The Unicode code point represented by the key event, if any.

If there is no Unicode code point, this value is zero.

Dead keys are represented as Unicode combining characters.

### hidUsage
The USB HID usage.

See <http://www.usb.org/developers/hidpage/Hut1_12v2.pdf> for more information.

### modifiers
The modifiers that were present when the key event occurred.

See <https://android.googlesource.com/platform/prebuilts/fuchsia_sdk/+/main/fidl/fuchsia.ui.input/input_event_constants.fidl> for the numerical values of the modifiers. Many of these are also replicated as static constants in this class.

See also:

- [modifiersPressed], which returns a Map of currently pressed modifiers and their keyboard side.
- [isModifierPressed], to see if a specific modifier is pressed.
- [isControlPressed], to see if a CTRL key is pressed.
- [isShiftPressed], to see if a SHIFT key is pressed.
- [isAltPressed], to see if an ALT key is pressed.
- [isMetaPressed], to see if a META key is pressed.

