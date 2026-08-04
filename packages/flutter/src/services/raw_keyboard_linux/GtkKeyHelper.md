---
title: GtkKeyHelper
slug: GtkKeyHelper-class
---

Helper class that uses GTK-specific key mappings.

This class is deprecated and will be removed. Platform specific key event data will no longer be available. See [KeyEvent] for what is available.

## 静态属性

### modifierCapsLock
This mask is used to check the [RawKeyEventDataLinux.modifiers] field to test whether the CAPS LOCK modifier key is on.

{@macro flutter.services.GtkKeyHelper.modifierShift}

### modifierControl
This mask is used to check the [RawKeyEventDataLinux.modifiers] field to test whether one of the CTRL modifier keys is pressed.

{@macro flutter.services.GtkKeyHelper.modifierShift}

### modifierMeta
This mask is used to check the [RawKeyEventDataLinux.modifiers] field to test whether one of the Meta(SUPER) modifier keys is pressed.

{@macro flutter.services.GtkKeyHelper.modifierShift}

### modifierMod1
This mask is used to check the [RawKeyEventDataLinux.modifiers] field to test whether the first modifier key is pressed (usually mapped to alt).

{@macro flutter.services.GtkKeyHelper.modifierShift}

### modifierMod2
This mask is used to check the [RawKeyEventDataLinux.modifiers] field to test whether the second modifier key is pressed (assumed to be mapped to num lock).

{@macro flutter.services.GtkKeyHelper.modifierShift}

### modifierShift
This mask is used to check the [RawKeyEventDataLinux.modifiers] field to test whether one of the SHIFT modifier keys is pressed.

{@template flutter.services.GtkKeyHelper.modifierShift}
Use this value if you need to decode the [RawKeyEventDataLinux.modifiers] field yourself, but it's much easier to use [isModifierPressed] if you just want to know if a modifier is pressed. This is especially true on GTK, since its modifiers don't include the effects of the current key event.
{@endtemplate}

