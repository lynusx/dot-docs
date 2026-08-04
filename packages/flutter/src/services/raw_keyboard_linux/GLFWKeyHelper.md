---
title: GLFWKeyHelper
slug: GLFWKeyHelper-class
---

Helper class that uses GLFW-specific key mappings.

This class is deprecated and will be removed. Platform specific key event data will no longer be available. See [KeyEvent] for what is available.

## 静态属性

### modifierAlt
This mask is used to check the [RawKeyEventDataLinux.modifiers] field to test whether one of the ALT modifier keys is pressed.

{@macro flutter.services.GLFWKeyHelper.modifierCapsLock}

### modifierCapsLock
This mask is used to check the [RawKeyEventDataLinux.modifiers] field to test whether the CAPS LOCK modifier key is on.

{@template flutter.services.GLFWKeyHelper.modifierCapsLock}
Use this value if you need to decode the [RawKeyEventDataLinux.modifiers] field yourself, but it's much easier to use [isModifierPressed] if you just want to know if a modifier is pressed. This is especially true on GLFW, since its modifiers don't include the effects of the current key event.
{@endtemplate}

### modifierControl
This mask is used to check the [RawKeyEventDataLinux.modifiers] field to test whether one of the CTRL modifier keys is pressed.

{@macro flutter.services.GLFWKeyHelper.modifierCapsLock}

### modifierMeta
This mask is used to check the [RawKeyEventDataLinux.modifiers] field to test whether one of the Meta(SUPER) modifier keys is pressed.

{@macro flutter.services.GLFWKeyHelper.modifierCapsLock}

### modifierNumericPad
This mask is used to check the [RawKeyEventDataLinux.modifiers] field to test whether any key in the numeric keypad is pressed.

{@macro flutter.services.GLFWKeyHelper.modifierCapsLock}

### modifierShift
This mask is used to check the [RawKeyEventDataLinux.modifiers] field to test whether one of the SHIFT modifier keys is pressed.

{@macro flutter.services.GLFWKeyHelper.modifierCapsLock}

