---
title: RawKeyEventDataMacOs
slug: RawKeyEventDataMacOs-class
---

macOS 平台特定的按键事件数据。

此类已废弃，即将被移除。特定于平台的按键事件数据将不再可用。可用内容参见 [KeyEvent]。

此对象包含从 macOS 的 `NSEvent` 接口获取的按键事件信息。

另请参阅：

- [RawKeyboard]，它使用此接口来暴露按键数据。

## 构造函数

### new

```dart
const RawKeyEventDataMacOs({
  String characters = '',
  String charactersIgnoringModifiers = '',
  int keyCode = 0,
  int modifiers = 0,
  int? specifiedLogicalKey,
})
```

创建一个 macOS 特定的按键事件数据结构。

## 静态属性

### deviceIndependentMask

用于仅获取与设备无关的修饰符标志，使应用程序能够屏蔽掉与设备相关的修饰符标志（包括事件合并信息）。

### modifierCapsLock

此掩码用于检测 [modifiers] 字段，判断 CAPS LOCK 修饰键是否处于开启状态。

{@template flutter.services.RawKeyEventDataMacOs.modifierCapsLock}
如果需要自行解码 [modifiers] 字段可使用此值，但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。
{@endtemplate}

### modifierCommand

此掩码用于检测 [modifiers] 字段，判断某个 CMD 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataMacOs.modifierCapsLock}

### modifierControl

此掩码用于检测 [modifiers] 字段，判断某个 CTRL 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataMacOs.modifierCapsLock}

### modifierFunction

此掩码用于检测 [modifiers] 字段，判断某个 FUNCTION 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataMacOs.modifierCapsLock}

### modifierHelp

此掩码用于检测 [modifiers] 字段，判断 HELP 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataMacOs.modifierCapsLock}

### modifierLeftCommand

此掩码用于检测 [modifiers] 字段，判断左侧 CMD 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataMacOs.modifierCapsLock}

### modifierLeftControl

此掩码用于检测 [modifiers] 字段，判断左侧 CTRL 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataMacOs.modifierCapsLock}

### modifierLeftOption

此掩码用于检测 [modifiers] 字段，判断左侧 ALT 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataMacOs.modifierCapsLock}

### modifierLeftShift

此掩码用于检测 [modifiers] 字段，判断左侧 SHIFT 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataMacOs.modifierCapsLock}

### modifierNumericPad

此掩码用于检测 [modifiers] 字段，判断数字键盘中是否有按键被按下。

{@macro flutter.services.RawKeyEventDataMacOs.modifierCapsLock}

### modifierOption

此掩码用于检测 [modifiers] 字段，判断某个 ALT 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataMacOs.modifierCapsLock}

### modifierRightCommand

此掩码用于检测 [modifiers] 字段，判断右侧 CMD 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataMacOs.modifierCapsLock}

### modifierRightControl

此掩码用于检测 [modifiers] 字段，判断右侧 CTRL 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataMacOs.modifierCapsLock}

### modifierRightOption

此掩码用于检测 [modifiers] 字段，判断右侧 ALT 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataMacOs.modifierCapsLock}

### modifierRightShift

此掩码用于检测 [modifiers] 字段，判断右侧 SHIFT 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataMacOs.modifierCapsLock}

### modifierShift

此掩码用于检测 [modifiers] 字段，判断某个 SHIFT 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataMacOs.modifierCapsLock}

## 实例属性

### characters

与按键抬起或按下事件相关联的 Unicode 字符。

另请参阅：

- [Apple 的 NSEvent 文档](https://developer.apple.com/documentation/appkit/nsevent/1534183-characters?language=objc)

### charactersIgnoringModifiers

按键事件产生的字符，视为没有任何修饰键（Shift 除外）生效时的情况。

另请参阅：

- [Apple 的 NSEvent 文档](https://developer.apple.com/documentation/appkit/nsevent/1524605-charactersignoringmodifiers?language=objc)

### keyCode

与按键事件相关联的键盘按键的虚拟按键代码。

另请参阅：

- [Apple 的 NSEvent 文档](https://developer.apple.com/documentation/appkit/nsevent/1534513-keycode?language=objc)

### modifiers

使用修饰符标志（Modifier Flags）中值表示的当前修饰键掩码。

另请参阅：

- [Apple 的 NSEvent 文档](https://developer.apple.com/documentation/appkit/nsevent/1535211-modifierflags?language=objc)

### specifiedLogicalKey

由嵌入层指定的逻辑按键，应使用该值而不是从原始数据推导得出。

macOS 嵌入层会检测键盘布局，并以一种无法从单个按键信息推导出的方式，把某些按键映射到逻辑按键。

这不是原生 macOS 按键事件的一部分。
