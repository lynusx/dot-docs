---
title: KeyDownEvent
slug: KeyDownEvent-class
---

An event indicating that the user has pressed a key down on the keyboard.

See also:

- [KeyRepeatEvent], a key event representing the user holding a key, causing repeated events.
- [KeyUpEvent], a key event representing the user releasing a key.
- [HardwareKeyboard], which produces this event.

## 构造函数

### new

```dart
const KeyDownEvent({
  required PhysicalKeyboardKey physicalKey,
  required LogicalKeyboardKey logicalKey,
  String? character,
  required Duration timeStamp,
  bool synthesized,
  ui.KeyEventDeviceType deviceType,
})
```

Creates a key event that represents the user pressing a key.

