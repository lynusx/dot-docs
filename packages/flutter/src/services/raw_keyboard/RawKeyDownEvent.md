---
title: RawKeyDownEvent
slug: RawKeyDownEvent-class
---

The user has pressed a key on the keyboard.

This class has been deprecated and will be removed. Use [KeyDownEvent] instead.

See also:

- [RawKeyboard], which uses this interface to expose key data.

## 构造函数

### new

```dart
const RawKeyDownEvent({
  required RawKeyEventData data,
  String? character,
  bool repeat,
})
```

Creates a key event that represents the user pressing a key.

