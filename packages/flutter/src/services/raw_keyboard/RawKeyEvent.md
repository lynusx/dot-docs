---
title: RawKeyEvent
slug: RawKeyEvent-class
---

定义原始按键事件的接口。

此类事件已废弃，未来会被移除。请改用 [KeyEvent] 类，也就是说，你会改用 [Focus.onKeyEvent]、[HardwareKeyboard] 和 [KeyboardListener] 来获取这些事件，而不是对应的原始按键事件。

原始按键事件会尽可能透传底层平台按键事件中的信息，因此保真度高，但可移植性低。

该事件还为 [physicalKey] 和 [logicalKey] 提供了抽象，分别描述按键的物理位置和逻辑含义。这两者是按键事件更具可移植性的表示方式，无论在哪个平台上都应产生相同的结果。

另请参阅：

- [LogicalKeyboardKey]，描述按键逻辑含义的对象。
- [PhysicalKeyboardKey]，描述按键物理位置的对象。
- [RawKeyDownEvent]，表示用户按下某个键的特化事件。
- [RawKeyUpEvent]，表示用户释放某个键的特化事件。
- [RawKeyboard]，通过此接口暴露按键数据。
- [RawKeyboardListener]，一个监听原始按键事件的组件。

## 构造函数

### new

```dart
const RawKeyEvent({
  required RawKeyEventData data,
  String? character,
  bool repeat = false,
})
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

### fromMessage

```dart
RawKeyEvent.fromMessage(Map<String, Object?> message)
```

根据 [SystemChannels.keyEvent] 通道上接收到的消息格式，创建一个具体的 [RawKeyEvent] 类。

[RawKeyEvent.repeat] 会根据当前键盘状态推导得出，而不是使用消息中的信息。

## 实例属性

### character

返回此次按键完成的 Unicode 字符（字形簇），如果有的话。

只有当此次按键（结合之前的按键，如果有的话）生成了一个字符时，此属性才会返回该字符，且仅在“按下”事件中返回。如果此次按键没有生成任何字符（例如“死键”或“组合键”），或对应的按键没有可视化表示（如修饰键或控制键），则返回 null。

由于某些字符（更准确地说是字形簇）由多个码位组成，此属性可能返回多个 Unicode 码位。

[character] 不会考虑输入法编辑器（IME）所做的编辑，也不会管理触屏设备上软键盘的可见性。若要合成文本，请使用 [TextField] 或 [CupertinoTextField] 组件，它们会自动处理键盘输入管理中的许多复杂细节。

### data

与该按键事件相关的、特定于平台的信息。

### isAltPressed

无设置器
如果按下了 ALT 修饰键，无论位于键盘的哪一侧，均返回 true。

此方法已废弃，即将被移除。请改用 [HardwareKeyboard.isAltPressed]。

在某些平台上（尤其是 Android），一些键盘上出现的 `AltGr` 键会被视为与 [LogicalKeyboardKey.altRight] 相同。在能够区分 `altRight` 与 `altGr` 的平台上，按下 `AltGr` 不会使此处返回 true，需要单独检测。

如果需要知道具体按下的是哪个 alt 键，请使用 [isKeyPressed]。

### isControlPressed

无设置器
如果按下了 CTRL 修饰键，无论位于键盘的哪一侧，均返回 true。

此方法已废弃，即将被移除。请改用 [HardwareKeyboard.isControlPressed]。

如果需要知道具体按下的是哪个 control 键，请使用 [isKeyPressed]。

### isMetaPressed

无设置器
如果按下了 META 修饰键，无论位于键盘的哪一侧，均返回 true。

此方法已废弃，即将被移除。请改用 [HardwareKeyboard.isMetaPressed]。

如果需要知道具体按下的是哪个 meta 键，请使用 [isKeyPressed]。

### isShiftPressed

无设置器
如果按下了 SHIFT 修饰键，无论位于键盘的哪一侧，均返回 true。

此方法已废弃，即将被移除。请改用 [HardwareKeyboard.isShiftPressed]。

如果需要知道具体按下的是哪个 shift 键，请使用 [isKeyPressed]。

### logicalKey

无设置器
返回一个表示所按下逻辑键的对象。

{@template flutter.services.RawKeyEvent.logicalKey}
此方法会综合考虑键位映射与修饰键（如 SHIFT）来确定应返回哪个逻辑键。

如果要查找某次按键产生的字符，请改用 [RawKeyEvent.character]。

如果要收集文本字符串，请使用 [TextField] 或 [CupertinoTextField] 组件，它们会自动处理键盘输入管理中的许多复杂细节，例如显示软键盘或与输入法编辑器（IME）交互。
{@endtemplate}

### physicalKey

无设置器
返回一个表示此按键物理位置的对象。

{@template flutter.services.RawKeyEvent.physicalKey}
[PhysicalKeyboardKey] 忽略键位映射、修饰键（如 SHIFT）以及按键上的标签。无论当前生效的是哪种键盘映射，它都按照该键在 QWERTY 键盘上的位置来描述其位置。

[PhysicalKeyboardKey] 用于描述和检测特定物理位置上的按键。

例如，如果想制作一个游戏，让 CAPS LOCK 键右侧的按键控制玩家向左移动，就应该把此 [physicalKey] 的结果与 [PhysicalKeyboardKey.keyA] 进行比较，因为在 QWERTY 键盘上那正是 CAPS LOCK 键旁边的按键。即使在法语键盘上，CAPS LOCK 旁边的键按下后产生的是“Q”，这里的比较结果也是一样的。

如果想让应用根据按键上显示的特定字符做出响应，而不关心按键的位置，请改用 [RawKeyEvent.logicalKey]。
{@endtemplate}

另请参阅：

- [logicalKey]，了解此事件产生的与位置无关的按键。
- [character]，了解此次按键产生的字符（如果有的话）。

### repeat

此事件是否为重复的按下事件。

当一个键被持续按住时，系统通常会先触发一次按下事件，随后触发一系列重复的按下事件。第一次事件的 [repeat] 为 false，后续事件的 [repeat] 为 true。

对于 [RawKeyUpEvent]，[repeat] 属性始终为 false。

## 实例方法

### isKeyPressed

```dart
bool isKeyPressed(LogicalKeyboardKey key)
```

如果给定的 [LogicalKeyboardKey] 已被按下，返回 true。

此方法已废弃，即将被移除。请改用 [HardwareKeyboard.isLogicalKeyPressed]。
