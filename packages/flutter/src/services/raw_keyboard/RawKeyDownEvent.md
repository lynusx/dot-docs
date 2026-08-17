---
title: RawKeyDownEvent
slug: RawKeyDownEvent-class
---

用户在键盘上按下了一个键。

此类已废弃，即将被移除。请改用 [KeyDownEvent]。

另请参阅：

- [RawKeyboard]，通过此接口暴露按键数据。

## 构造函数

### new

```dart
const RawKeyDownEvent({
  required RawKeyEventData data,
  String? character,
  bool repeat,
})
```

创建一个表示用户按下某个键的按键事件。

