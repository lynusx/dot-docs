---
title: RawKeyEventDataWindows
slug: RawKeyEventDataWindows-class
---

Windows 平台特定的按键事件数据。

此类已废弃。特定于平台的按键事件数据将不再可用。可用内容参见 [KeyEvent]。

此对象包含从 Windows 的 win32 API 获取的按键事件信息。

另请参阅：

- [RawKeyboard]，它使用此接口来暴露按键数据。

## 构造函数

### new

```dart
const RawKeyEventDataWindows({
  int keyCode = 0,
  int scanCode = 0,
  int characterCodePoint = 0,
  int modifiers = 0,
})
```

创建一个 Windows 特定的按键事件数据结构。

## 静态属性

### modifierAlt

此掩码用于检测 [modifiers] 字段，判断某个 ALT 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataWindows.modifierShift}

### modifierCaps

此掩码用于检测 [modifiers] 字段，判断 CAPS LOCK 键是否被按下。

{@macro flutter.services.RawKeyEventDataWindows.modifierShift}

### modifierControl

此掩码用于检测 [modifiers] 字段，判断某个 CTRL 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataWindows.modifierShift}

### modifierLeftAlt

此掩码用于检测 [modifiers] 字段，判断左侧 ALT 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataWindows.modifierShift}

### modifierLeftControl

此掩码用于检测 [modifiers] 字段，判断左侧 CTRL 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataWindows.modifierShift}

### modifierLeftMeta

此掩码用于检测 [modifiers] 字段，判断左侧 WIN 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataWindows.modifierShift}

### modifierLeftShift

此掩码用于检测 [modifiers] 字段，判断左侧 SHIFT 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataWindows.modifierShift}

### modifierNumLock

此掩码用于检测 [modifiers] 字段，判断 NUM LOCK 键是否被按下。

{@macro flutter.services.RawKeyEventDataWindows.modifierShift}

### modifierRightAlt

此掩码用于检测 [modifiers] 字段，判断右侧 ALT 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataWindows.modifierShift}

### modifierRightControl

此掩码用于检测 [modifiers] 字段，判断右侧 CTRL 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataWindows.modifierShift}

### modifierRightMeta

此掩码用于检测 [modifiers] 字段，判断右侧 WIN 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataWindows.modifierShift}

### modifierRightShift

此掩码用于检测 [modifiers] 字段，判断右侧 SHIFT 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataWindows.modifierShift}

### modifierScrollLock

此掩码用于检测 [modifiers] 字段，判断 SCROLL LOCK 键是否被按下。

{@macro flutter.services.RawKeyEventDataWindows.modifierShift}

### modifierShift

此掩码用于检测 [modifiers] 字段，判断某个 SHIFT 修饰键是否被按下。

{@template flutter.services.RawKeyEventDataWindows.modifierShift}
如果需要自行解码 [modifiers] 字段可使用此值，但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。
{@endtemplate}

## 实例属性

### characterCodePoint

按键事件所代表的 Unicode 码位（如果有的话）。

如果没有 Unicode 码位，则此值为 0。

### keyCode

此按键事件对应的硬件按键代码。

这是被按下的物理按键，而不是 Unicode 字符。Unicode 字符参见 [characterCodePoint]。

### modifiers

当前修饰键的掩码。修饰键的取值必须与 Windows 嵌入层保持同步。参见：https://github.com/flutter/flutter/blob/230240c56880f2c19bf92d2c32203b064054f173/engine/src/flutter/shell/platform/windows/keyboard_key_channel_handler.cc#L44

### scanCode

此按键事件对应的硬件扫描代码 ID。

这些值并不可靠，且因设备而异，因此这些信息主要用于调试。
