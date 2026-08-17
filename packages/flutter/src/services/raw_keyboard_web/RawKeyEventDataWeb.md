---
title: RawKeyEventDataWeb
slug: RawKeyEventDataWeb-class
---

Web 平台特定的按键事件数据。

此类已废弃。特定于平台的按键事件数据将不再可用。可用内容参见 [KeyEvent]。

另请参阅：

- [RawKeyboard]，它使用此接口来暴露按键数据。

## 构造函数

### new

```dart
const RawKeyEventDataWeb({
  required String code,
  required String key,
  int location = 0,
  int metaState = modifierNone,
  int keyCode = 0,
})
```

创建一个 Web 特定的按键事件数据结构。

## 静态属性

### modifierAlt

此掩码用于检测 [metaState] 字段，判断某个 ALT 修饰键是否被按下。

如果需要自行解码 [metaState] 字段可使用此值，但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierCapsLock

此掩码用于检测 [metaState] 字段，判断 CAPS LOCK 修饰键是否处于开启状态。

如果需要自行解码 [metaState] 字段可使用此值，但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierControl

此掩码用于检测 [metaState] 字段，判断某个 CTRL 修饰键是否被按下。

如果需要自行解码 [metaState] 字段可使用此值，但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierMeta

此掩码用于检测 [metaState] 字段，判断某个 META 修饰键是否被按下。

如果需要自行解码 [metaState] 字段可使用此值，但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierNone

[metaState] 字段中没有任何修饰键被按下。

如果需要自行解码 [metaState] 字段可使用此值，但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierNumLock

此掩码用于检测 [metaState] 字段，判断 NUM LOCK 修饰键是否处于开启状态。

如果需要自行解码 [metaState] 字段可使用此值，但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierScrollLock

此掩码用于检测 [metaState] 字段，判断 SCROLL LOCK 修饰键是否处于开启状态。

如果需要自行解码 [metaState] 字段可使用此值，但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierShift

此掩码用于检测 [metaState] 字段，判断某个 SHIFT 修饰键是否被按下。

如果需要自行解码 [metaState] 字段可使用此值，但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

## 实例属性

### code

与此事件对应的 `KeyboardEvent.code`。

[code] 代表键盘上的一个物理按键，其值不会因键盘布局或修饰键的状态而改变。

更多信息参见 <https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/code>。

### key

与此事件对应的 `KeyboardEvent.key`。

[key] 代表用户按下的按键，会考虑到 Shift 等修饰键的状态，以及键盘的区域设置和布局。

更多信息参见 <https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/key>。

### keyCode

与此事件对应的 `KeyboardEvent.keyCode`。

更多信息参见 <https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/keyCode>。

### location

与此事件对应的 `KeyboardEvent.location`。

[location] 代表按键在键盘或其他输入设备上的位置，例如左右修饰键，或数字键盘上的按键。

更多信息参见 <https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/location>。

### metaState

按键事件发生时存在的修饰键状态。

[metaState] 的数值参见 Web 引擎中的 `lib/src/engine/keyboard.dart`。这些常量在此类中也以静态常量的形式被复制了一份。

另请参阅：

- [modifiersPressed]，返回一个映射（Map），表示当前被按下的修饰键及其所在的键盘侧。
- [isModifierPressed]，用于查看某个特定修饰键是否被按下。
- [isControlPressed]，用于查看 CTRL 键是否被按下。
- [isShiftPressed]，用于查看 SHIFT 键是否被按下。
- [isAltPressed]，用于查看 ALT 键是否被按下。
- [isMetaPressed]，用于查看 META 键是否被按下。
