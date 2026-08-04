---
title: KeyboardSide
slug: KeyboardSide-enum
---

An enum describing the side of the keyboard that a key is on, to allow discrimination between which key is pressed (e.g. the left or right SHIFT key).

This enum is deprecated and will be removed. There is no direct substitute planned, since this enum will no longer be necessary once [RawKeyEvent] and associated APIs are removed.

See also:

- [RawKeyEventData.isModifierPressed], which accepts this enum as an argument.

## 枚举值

### any
Matches if either the left, right or both versions of the key are pressed.

### left
Matches the left version of the key.

### right
Matches the right version of the key.

### all
Matches the left and right version of the key pressed simultaneously.

