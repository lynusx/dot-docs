---
title: KeyRepeatEvent
slug: KeyRepeatEvent-class
---

An event indicating that the user has been holding a key on the keyboard and causing repeated events.

Repeat events are not guaranteed and are provided only if supported by the underlying platform.

See also:

- [KeyDownEvent], a key event representing the user pressing a key.
- [KeyUpEvent], a key event representing the user releasing a key.
- [HardwareKeyboard], which produces this event.

## 构造函数

### new

```dart
const KeyRepeatEvent({
  required PhysicalKeyboardKey physicalKey,
  required LogicalKeyboardKey logicalKey,
  String? character,
  required Duration timeStamp,
  ui.KeyEventDeviceType deviceType,
})
```

Creates a key event that represents the user pressing a key.

