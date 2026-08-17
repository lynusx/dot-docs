---
title: KeyData
slug: KeyData-class
---

关于一次按键事件的信息。

## 构造函数

### new

```dart
const KeyData({
  required Duration timeStamp,
  required KeyEventType type,
  required int physical,
  required int logical,
  required String? character,
  required bool synthesized,
  KeyEventDeviceType deviceType = KeyEventDeviceType.keyboard,
})
```

创建一个表示按键事件的对象。

## 实例属性

### character

该事件对应的字符输入。

对于抬起（up）事件会被忽略。

### deviceType

描述此事件来源的设备类型（键盘、方向键等）。

### logical

发生变化的逻辑按键的键码。

### physical

发生变化的物理按键的键码。

### synthesized

如果 [synthesized] 为 `true`，表示此事件并非对应一个原生事件。

尽管 Flutter 的大多数键盘事件都是由原生事件转换而来，但也有一些事件并非基于原生事件，而是为了符合 Flutter 的按键事件模型（详见框架中 `HardwareKeyboard` 类的文档）而合成出来的。

例如，当窗口失去焦点时，某些按键的按下或抬起事件可能会丢失。有些平台提供了查询某个按键是否处于按住状态的方式。如果嵌入层（embedder）检测到自身内部记录与系统返回的状态不一致，就会合成一个相应的事件来同步状态，同时不破坏事件模型。

再举一个例子，macOS 对 CapsLock（大写锁定）键的处理比较特殊：它会在交替按下时才发送按下和抬起事件，以表示锁定切换的方向，而不是表示物理按键本身的状态变化。macOS 的嵌入层应当将行为归一化：把一次原生的按下事件转换为一次按下事件、紧跟着一次合成的抬起事件；原生的抬起事件同样转换为一次按下事件、紧跟着一次合成的抬起事件。

合成事件的 [timeStamp] 并不可靠，不应将其当作按键实际按下或抬起的真实时间来处理。

[KeyRepeatEvent] 永远不会被合成。

### timeStamp

事件分发的时间，相对于一个任意的时间线。

对于合成事件，[timeStamp] 可能并非按键实际按下或释放的真实时间。

### type

该事件的类型。

## 实例方法

### toStringFull

```dart
String toStringFull()
```

返回此对象中信息的完整文本描述。
