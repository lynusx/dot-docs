---
title: KeyUpEvent
slug: KeyUpEvent-class
---

An event indicating that the user has released a key on the keyboard.

See also:

- [KeyDownEvent], a key event representing the user pressing a key.
- [KeyRepeatEvent], a key event representing the user holding a key, causing repeated events.
- [HardwareKeyboard], which produces this event.

## 构造函数

### new

```dart
const KeyUpEvent({
  required PhysicalKeyboardKey physicalKey,
  required LogicalKeyboardKey logicalKey,
  required Duration timeStamp,
  bool synthesized,
  ui.KeyEventDeviceType deviceType,
})
```

Creates a key event that represents the user pressing a key.

