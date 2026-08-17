---
title: KeyEvent
slug: KeyEvent-class
---

定义键盘按键事件的接口。

[KeyEvent] 为跨平台的硬件键盘按键事件信息提供了统一的模型。

另请参阅：

- [HardwareKeyboard]，完整介绍了按键事件模型及处理方式。
- [KeyDownEvent]，表示用户按下某个键的子类。
- [KeyRepeatEvent]，表示用户按住某个键、导致重复事件发生的子类。
- [KeyUpEvent]，表示用户释放某个键的子类。

## 构造函数

### new

```dart
const KeyEvent({
  required PhysicalKeyboardKey physicalKey,
  required LogicalKeyboardKey logicalKey,
  String? character,
  required Duration timeStamp,
  ui.KeyEventDeviceType deviceType = ui.KeyEventDeviceType.keyboard,
  bool synthesized = false,
})
```

通过提供各个字段来创建一个 const KeyEvent。

## 实例属性

### character

返回此次按键完成时输入的 Unicode 字符（字形簇），如果有的话。

只有当此次按键——连同任何在此之前的按键——生成了一个字符，且仅在"按下"事件中，此方法才会返回字符。如果该按键没有生成任何字符（例如"死键"或"组合键"），或对应的按键是没有可视表示形式的按键（如修饰键或控制键），则返回 null。如果这是一个"释放"事件，同样返回 null。

此方法可能返回多个 Unicode 码位，因为有些字符（更准确地说是字形簇）由不止一个码位组成。

[character] 不会考虑输入法编辑器（IME）所做的编辑，也不管理触摸设备上软键盘的可见性。若要处理文本输入，请使用 [TextField] 或 [CupertinoTextField] 组件，因为它们会自动处理管理键盘输入的许多复杂情况。

[character] 在 [KeyUpEvent] 中不可用。

### deviceType

此按键事件的来源设备类型。

并非所有平台都能提供准确的类型。

默认为 [ui.KeyEventDeviceType.keyboard]。

### logicalKey

返回一个代表所按下逻辑按键的对象。

{@template flutter.services.KeyEvent.logicalKey}
此方法会考虑按键映射表和修饰键（如 SHIFT），从而确定应返回哪个逻辑按键。

如果你要查找按键事件产生的字符，请改用 [KeyEvent.character]。

如果你要收集文本字符串，请使用 [TextField] 或 [CupertinoTextField] 组件，因为它们会自动处理管理键盘输入的许多复杂情况，比如显示软键盘或与输入法编辑器（IME）交互。
{@endtemplate}

### physicalKey

返回一个代表此按键物理位置的对象。

[PhysicalKeyboardKey] 表示从键盘发送的 USB HID 代码，忽略按键映射表、修饰键（如 SHIFT）以及按键上的标签。

[PhysicalKeyboardKey] 用于描述和判断某个特定位置上的按键。[PhysicalKeyboardKey] 可能带有一个名称，但该名称只是一个助记符（"keyA" 比 0x70004 更容易记住），源自该键在 QWERTY 键盘上的作用。这个名称并不代表该键实际的作用（物理上的 "keyA" 在 AZERTY 键盘上可能是 Q 键）。

举例来说，如果你想做一个游戏，让 CAPS LOCK 右侧的按键控制玩家向左移动，你需要比较的是物理按键与 [PhysicalKeyboardKey.keyA]，因为在 QWERTY 键盘上，那正是 CAPS LOCK 旁边的按键。即使在 AZERTY 键盘上，CAPS LOCK 旁边的按键按下后产生的是 "Q"，这里返回的结果也是一样的。

如果你想让应用响应带有特定字符的按键，而不管该按键的位置在哪，请改用 [KeyEvent.logicalKey]。

另外，尽管物理按键是用 USB HID 代码来定义的，但它们的值不一定与硬件实际产生、传递给驱动的 HID 代码相同。在大多数平台上，Flutter 都必须把平台的表示形式映射回一个 HID 代码，因为原始的 HID 代码并未被提供。之所以选用 USB HID，是因为它是一个定义完善的标准，适合用来指代 Flutter 应用可能遇到的各种按键。

另请参阅：

- [logicalKey]，获取此事件所产生的、与位置无关的按键。
- [character]，获取此次按键产生的字符（如果有的话）。

### synthesized

此事件是否由 Flutter 合成，以同步按键状态。

非 [synthesized] 事件是从原生事件转换而来的，一个原生事件只能转换为一个非 [synthesized] 事件。转换过程中某些属性可能会发生变化（例如，必要时原生的重复事件可能被转换为 Flutter 的按下事件）。

[synthesized] 事件是在没有源原生事件的情况下创建的，用于同步按键状态。例如，如果原生平台显示某个此前被按住的 shift 键，在未分发按键释放事件的情况下不知何故已被释放（很可能是因为失去了焦点），就会添加一个合成的按键释放事件，以规整化事件流。

有关规整化事件模型的详细介绍，请参阅 [HardwareKeyboard]。

默认为 false。

### timeStamp

事件发生的时间，相对于某个任意的起始点。

所有事件共享同一个 timeStamp 原点。
</content>
