---
title: RawKeyEventDataFuchsia
slug: RawKeyEventDataFuchsia-class
---

特定于 Fuchsia 平台的按键事件数据。

此类已废弃，即将被移除。特定于平台的按键事件数据将不再可用，可用内容请参见 [KeyEvent]。

此对象包含从 Fuchsia 的 `KeyData` 接口获取的按键事件信息。

另请参阅：

- [RawKeyboard]，通过此接口暴露按键数据。

## 构造函数

### new

```dart
const RawKeyEventDataFuchsia({
  int hidUsage = 0,
  int codePoint = 0,
  int modifiers = 0,
})
```

创建特定于 Fuchsia 的按键事件数据结构。

## 静态属性

### modifierAlt

此掩码用于检查 [modifiers] 字段，判断是否有一个 ALT 修饰键被按下。

如果需要自行解码 [modifiers] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierCapsLock

此掩码用于检查 [modifiers] 字段，判断 CAPS LOCK 修饰键是否处于开启状态。

如果需要自行解码 [modifiers] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierControl

此掩码用于检查 [modifiers] 字段，判断是否有一个 CTRL 修饰键被按下。

如果需要自行解码 [modifiers] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierLeftAlt

此掩码用于检查 [modifiers] 字段，判断左侧 ALT 修饰键是否被按下。

如果需要自行解码 [modifiers] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierLeftControl

此掩码用于检查 [modifiers] 字段，判断左侧 CTRL 修饰键是否被按下。

如果需要自行解码 [modifiers] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierLeftMeta

此掩码用于检查 [modifiers] 字段，判断左侧 META 修饰键是否被按下。

如果需要自行解码 [modifiers] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierLeftShift

此掩码用于检查 [modifiers] 字段，判断左侧 SHIFT 修饰键是否被按下。

如果需要自行解码 [modifiers] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierMeta

此掩码用于检查 [modifiers] 字段，判断是否有一个 META 修饰键被按下。

如果需要自行解码 [modifiers] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierNone

如果 [modifiers] 字段等于此值，表示没有任何修饰键被按下。

如果需要自行解码 [modifiers] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierRightAlt

此掩码用于检查 [modifiers] 字段，判断右侧 ALT 修饰键是否被按下。

如果需要自行解码 [modifiers] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierRightControl

此掩码用于检查 [modifiers] 字段，判断右侧 CTRL 修饰键是否被按下。

如果需要自行解码 [modifiers] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierRightMeta

此掩码用于检查 [modifiers] 字段，判断右侧 META 修饰键是否被按下。

如果需要自行解码 [modifiers] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierRightShift

此掩码用于检查 [modifiers] 字段，判断右侧 SHIFT 修饰键是否被按下。

如果需要自行解码 [modifiers] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierShift

此掩码用于检查 [modifiers] 字段，判断是否有一个 SHIFT 修饰键被按下。

如果需要自行解码 [modifiers] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

## 实例属性

### codePoint

此按键事件所表示的 Unicode 码位（如果有的话）。

如果没有对应的 Unicode 码位，此值为零。

死键以 Unicode 组合字符的形式表示。

### hidUsage

USB HID usage 值。

更多信息参见 <http://www.usb.org/developers/hidpage/Hut1_12v2.pdf>。

### modifiers

此按键事件发生时存在的修饰键状态。

modifiers 的具体数值参见 <https://android.googlesource.com/platform/prebuilts/fuchsia_sdk/+/main/fidl/fuchsia.ui.input/input_event_constants.fidl>。这些常量中的许多也在此类中以静态常量的形式复现。

另请参阅：

- [modifiersPressed]，返回一个映射，记录当前已按下的修饰键及其所在的键盘侧别。
- [isModifierPressed]，用于查看某个特定修饰键是否被按下。
- [isControlPressed]，用于查看 CTRL 键是否被按下。
- [isShiftPressed]，用于查看 SHIFT 键是否被按下。
- [isAltPressed]，用于查看 ALT 键是否被按下。
- [isMetaPressed]，用于查看 META 键是否被按下。
