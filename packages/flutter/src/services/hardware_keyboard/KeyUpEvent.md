---
title: KeyUpEvent
slug: KeyUpEvent-class
---

表示用户释放键盘上某个键的事件。

另请参阅：

- [KeyDownEvent]，表示用户按下某个键的按键事件。
- [KeyRepeatEvent]，表示用户按住某个键、导致重复事件发生的按键事件。
- [HardwareKeyboard]，产生此事件的类。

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

创建一个表示用户按下某个键的按键事件。
</content>
