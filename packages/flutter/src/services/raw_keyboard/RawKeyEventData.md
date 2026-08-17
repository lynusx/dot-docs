---
title: RawKeyEventData
slug: RawKeyEventData-class
---

特定于平台的按键事件数据的基类。

此类已废弃，即将被移除。特定于平台的按键事件数据将不再可用，可用内容请参见 [KeyEvent]。

设立此基类是为了给每个目标平台的按键事件数据结构提供一个共同的类型。

另请参阅：

- [RawKeyEventDataAndroid]，Android 平台的特化类。
- [RawKeyEventDataFuchsia]，Fuchsia 平台的特化类。
- [RawKeyDownEvent] 和 [RawKeyUpEvent]，持有对 [RawKeyEventData] 子类引用的类。
- [RawKeyboard]，通过这些接口暴露按键数据。

## 构造函数

### new

```dart
const RawKeyEventData()
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

## 实例属性

### isAltPressed

无设置器
如果此事件发生时按下了 ALT 修饰键，无论位于键盘的哪一侧，均返回 true。

此方法已废弃，即将被移除。请改用 [HardwareKeyboard.isAltPressed]。

如果需要知道具体按下的是哪个 alt 键，请使用 [isModifierPressed]。

### isControlPressed

无设置器
如果此事件发生时按下了 CTRL 修饰键，无论位于键盘的哪一侧，均返回 true。

此方法已废弃，即将被移除。请改用 [HardwareKeyboard.isControlPressed]。

如果需要知道具体按下的是哪个 control 键，请使用 [isModifierPressed]。

### isMetaPressed

无设置器
如果此事件发生时按下了 META 修饰键，无论位于键盘的哪一侧，均返回 true。

此方法已废弃，即将被移除。请改用 [HardwareKeyboard.isMetaPressed]。

如果需要知道具体按下的是哪个 meta 键，请使用 [isModifierPressed]。

### isShiftPressed

无设置器
如果此事件发生时按下了 SHIFT 修饰键，无论位于键盘的哪一侧，均返回 true。

此方法已废弃，即将被移除。请改用 [HardwareKeyboard.isShiftPressed]。

如果需要知道具体按下的是哪个 shift 键，请使用 [isModifierPressed]。

### keyLabel

无设置器
返回表示此按键标签的 Unicode 字符串。

如果某个按键没有标签数据，此值为空字符串。

{@template flutter.services.RawKeyEventData.keyLabel}
不要使用 [keyLabel] 来合成文本字符串：它缺少对组合字符等特殊字符的 Unicode 字符串特殊处理，也没有考虑修饰键的影响。

如果要查找某次按键产生的字符，请改用 [RawKeyEvent.character]。

如果要合成文本字符串，请使用 [TextField] 或 [CupertinoTextField] 组件，它们会自动处理键盘输入管理中的许多复杂细节，例如显示软键盘或与输入法编辑器（IME）交互。
{@endtemplate}

### logicalKey

无设置器
返回一个表示所按下逻辑键的对象。

{@macro flutter.services.RawKeyEvent.logicalKey}

另请参阅：

- [physicalKey]，了解此事件产生的与位置相关的按键。
- [RawKeyEvent.logicalKey]，在事件上可以获取到此值。

### modifiersPressed

无设置器
返回一个映射，记录此事件发生时所按下的修饰键及其所在的键盘一侧或两侧。

此方法已废弃，即将被移除。若需要等效信息，请查看 [HardwareKeyboard.logicalKeysPressed]。

### physicalKey

无设置器
返回一个对象，表示此按键在 QWERTY 键盘上的物理位置。

{@macro flutter.services.RawKeyEvent.physicalKey}

另请参阅：

- [logicalKey]，了解此事件产生的与位置无关的按键。
- [RawKeyEvent.physicalKey]，在事件上可以获取到此值。

## 实例方法

### getModifierSide

```dart
KeyboardSide? getModifierSide(ModifierKey key)
```

返回一个 [KeyboardSide] 枚举值，描述此事件发生时给定的键盘修饰键位于哪一侧或哪几侧被按下。

此方法已废弃，即将被移除。

如果此事件发生时该修饰键未被按下，返回 null。如果给定的按键在键盘上只出现在一个位置，按下时返回 [KeyboardSide.all]。如果给定平台未指定具体侧别，返回 [KeyboardSide.any]。

### isModifierPressed

```dart
bool isModifierPressed(
  ModifierKey key, {
  KeyboardSide side = KeyboardSide.any,
})
```

如果此事件发生时按下了给定的 [ModifierKey]，返回 true。

此方法已废弃，即将被移除。若需要等效信息，请查看 [HardwareKeyboard.logicalKeysPressed]。

如果指定了 [side]，则检测范围会限制在键盘的指定一侧。默认会检测该键在键盘任意一侧被按下的情况。如果该键在键盘上只有一个实例，[side] 会被忽略。

### shouldDispatchEvent

```dart
bool shouldDispatchEvent()
```

是否应当派发某次按下事件，以及随之而来的对应松开事件。

按照 Flutter 的事件模型，某些平台上的特定事件不应派发给监听器。例如在 macOS 上，为了与其他平台保持一致，Fn 键会被跳过；在 Win32 上，为 IME 派发的事件（`VK_PROCESSKEY`）也会被跳过。

每次按下事件都会调用此方法。默认情况下，此方法始终返回 true。子类应重写此方法，以定义特定平台的过滤规则。如果此方法对某条事件消息返回 false，该事件将不会被派发给监听器，而是立即以 “handled: true” 响应。此外，随后使用相同物理键的松开事件也会被一并跳过。
