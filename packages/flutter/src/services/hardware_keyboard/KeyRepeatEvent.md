---
title: KeyRepeatEvent
slug: KeyRepeatEvent-class
---

表示用户一直按住键盘上某个键、从而导致重复事件发生的事件。

重复事件不保证一定会发生，只有在底层平台支持时才会提供。

另请参阅：

- [KeyDownEvent]，表示用户按下某个键的按键事件。
- [KeyUpEvent]，表示用户释放某个键的按键事件。
- [HardwareKeyboard]，产生此事件的类。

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

创建一个表示用户按下某个键的按键事件。
</content>
