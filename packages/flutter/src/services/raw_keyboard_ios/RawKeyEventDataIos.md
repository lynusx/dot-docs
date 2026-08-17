---
title: RawKeyEventDataIos
slug: RawKeyEventDataIos-class
---

特定于 iOS 平台的按键事件数据。

此类已废弃，即将被移除。特定于平台的按键事件数据将不再可用，可用内容请参见 [KeyEvent]。

此对象包含从 iOS 的 `UIKey` 接口获取的按键事件信息。

另请参阅：

- [RawKeyboard]，通过此接口暴露按键数据。

## 构造函数

### new

```dart
const RawKeyEventDataIos({
  String characters = '',
  String charactersIgnoringModifiers = '',
  int keyCode = 0,
  int modifiers = 0,
})
```

创建特定于 iOS 的按键事件数据结构。

## 静态属性

### deviceIndependentMask

用于只获取与设备无关的修饰键标志，使应用能够屏蔽掉与设备相关的修饰键标志（包括事件合并信息）。

### modifierCapsLock

此掩码用于检查 [modifiers] 字段，判断 CAPS LOCK 修饰键是否处于开启状态。

{@template flutter.services.RawKeyEventDataIos.modifierCapsLock}
如果需要自行解码 [modifiers] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。
{@endtemplate}

### modifierCommand

此掩码用于检查 [modifiers] 字段，判断是否有一个 CMD 修饰键被按下。

{@macro flutter.services.RawKeyEventDataIos.modifierCapsLock}

### modifierControl

此掩码用于检查 [modifiers] 字段，判断是否有一个 CTRL 修饰键被按下。

{@macro flutter.services.RawKeyEventDataIos.modifierCapsLock}

### modifierFunction

此掩码用于检查 [modifiers] 字段，判断是否有一个 FUNCTION 修饰键被按下。

{@macro flutter.services.RawKeyEventDataIos.modifierCapsLock}

### modifierHelp

此掩码用于检查 [modifiers] 字段，判断 HELP 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataIos.modifierCapsLock}

### modifierLeftCommand

此掩码用于检查 [modifiers] 字段，判断左侧 CMD 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataIos.modifierCapsLock}

### modifierLeftControl

此掩码用于检查 [modifiers] 字段，判断左侧 CTRL 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataIos.modifierCapsLock}

### modifierLeftOption

此掩码用于检查 [modifiers] 字段，判断左侧 ALT 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataIos.modifierCapsLock}

### modifierLeftShift

此掩码用于检查 [modifiers] 字段，判断左侧 SHIFT 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataIos.modifierCapsLock}

### modifierNumericPad

此掩码用于检查 [modifiers] 字段，判断数字小键盘上是否有任意键被按下。

{@macro flutter.services.RawKeyEventDataIos.modifierCapsLock}

### modifierOption

此掩码用于检查 [modifiers] 字段，判断是否有一个 ALT 修饰键被按下。

{@macro flutter.services.RawKeyEventDataIos.modifierCapsLock}

### modifierRightCommand

此掩码用于检查 [modifiers] 字段，判断右侧 CMD 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataIos.modifierCapsLock}

### modifierRightControl

此掩码用于检查 [modifiers] 字段，判断右侧 CTRL 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataIos.modifierCapsLock}

### modifierRightOption

此掩码用于检查 [modifiers] 字段，判断右侧 ALT 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataIos.modifierCapsLock}

### modifierRightShift

此掩码用于检查 [modifiers] 字段，判断右侧 SHIFT 修饰键是否被按下。

{@macro flutter.services.RawKeyEventDataIos.modifierCapsLock}

### modifierShift

此掩码用于检查 [modifiers] 字段，判断是否有一个 SHIFT 修饰键被按下。

{@macro flutter.services.RawKeyEventDataIos.modifierCapsLock}

## 实例属性

### characters

与某次按键松开或按下事件关联的 Unicode 字符。

另请参阅：

- [Apple 的 UIKey 文档](https://developer.apple.com/documentation/uikit/uikey/3526130-characters?language=objc)

### charactersIgnoringModifiers

按键事件生成的字符，如同没有任何修饰键（Shift 除外）参与一样。

另请参阅：

- [Apple 的 UIKey 文档](https://developer.apple.com/documentation/uikit/uikey/3526131-charactersignoringmodifiers?language=objc)

### keyCode

与某次按键事件关联的键盘按键的虚拟键码。

另请参阅：

- [Apple 的 UIKey 文档](https://developer.apple.com/documentation/uikit/uikey/3526132-keycode?language=objc)

### modifiers

当前修饰键的掩码，使用 Modifier Flags 中的取值。

另请参阅：

- [Apple 的 UIKey 文档](https://developer.apple.com/documentation/uikit/uikey/3526133-modifierflags?language=objc)
