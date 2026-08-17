---
title: RawKeyEventDataAndroid
slug: RawKeyEventDataAndroid-class
---

特定于 Android 平台的按键事件数据。

此类已废弃，即将被移除。特定于平台的按键事件数据将不再可用，可用内容请参见 [KeyEvent]。

此对象包含从 Android 的 `KeyEvent` 接口获取的按键事件信息。

另请参阅：

- [RawKeyboard]，通过此接口暴露按键数据。

## 构造函数

### new

```dart
const RawKeyEventDataAndroid({
  int flags = 0,
  int codePoint = 0,
  int plainCodePoint = 0,
  int keyCode = 0,
  int scanCode = 0,
  int metaState = 0,
  int eventSource = 0,
  int vendorId = 0,
  int productId = 0,
  int deviceId = 0,
  int repeatCount = 0,
})
```

创建特定于 Android 的按键事件数据结构。

## 静态属性

### modifierAlt

此掩码用于检查 [metaState] 字段，判断是否有一个 ALT 修饰键被按下。

如果需要自行解码 [metaState] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierCapsLock

此掩码用于检查 [metaState] 字段，判断 CAPS LOCK 修饰键是否处于开启状态。

如果需要自行解码 [metaState] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierControl

此掩码用于检查 [metaState] 字段，判断是否有一个 CTRL 修饰键被按下。

如果需要自行解码 [metaState] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierFunction

此掩码用于检查 [metaState] 字段，判断 Function 修饰键（Fn）是否被按下。

如果需要自行解码 [metaState] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierLeftAlt

此掩码用于检查 [metaState] 字段，判断左侧 ALT 修饰键是否被按下。

如果需要自行解码 [metaState] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierLeftControl

此掩码用于检查 [metaState] 字段，判断左侧 CTRL 修饰键是否被按下。

如果需要自行解码 [metaState] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierLeftMeta

此掩码用于检查 [metaState] 字段，判断左侧 META 修饰键是否被按下。

如果需要自行解码 [metaState] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierLeftShift

此掩码用于检查 [metaState] 字段，判断左侧 SHIFT 修饰键是否被按下。

如果需要自行解码 [metaState] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierMeta

此掩码用于检查 [metaState] 字段，判断是否有一个 META 修饰键被按下。

如果需要自行解码 [metaState] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierNone

表示 [metaState] 字段中没有任何修饰键被按下。

如果需要自行解码 [metaState] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierNumLock

此掩码用于检查 [metaState] 字段，判断 NUM LOCK 修饰键是否处于开启状态。

如果需要自行解码 [metaState] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierRightAlt

此掩码用于检查 [metaState] 字段，判断右侧 ALT 修饰键是否被按下。

如果需要自行解码 [metaState] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierRightControl

此掩码用于检查 [metaState] 字段，判断右侧 CTRL 修饰键是否被按下。

如果需要自行解码 [metaState] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierRightMeta

此掩码用于检查 [metaState] 字段，判断右侧 META 修饰键是否被按下。

如果需要自行解码 [metaState] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierRightShift

此掩码用于检查 [metaState] 字段，判断右侧 SHIFT 修饰键是否被按下。

如果需要自行解码 [metaState] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierScrollLock

此掩码用于检查 [metaState] 字段，判断 SCROLL LOCK 修饰键是否处于开启状态。

如果需要自行解码 [metaState] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierShift

此掩码用于检查 [metaState] 字段，判断是否有一个 SHIFT 修饰键被按下。

如果需要自行解码 [metaState] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

### modifierSym

此掩码用于检查 [metaState] 字段，判断 SYM 修饰键是否被按下。

如果需要自行解码 [metaState] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。

## 实例属性

### codePoint

此按键事件所表示的 Unicode 码位（如果有的话）。

如果没有对应的 Unicode 码位，此值为零。

死键（dead key）以 Unicode 组合字符的形式表示。

更多信息参见 <https://developer.android.com/reference/android/view/KeyEvent.html#getUnicodeChar()>。

### deviceId

产生该事件的设备 ID。

参见 https://developer.android.com/reference/android/view/InputDevice.html#getId()

### eventSource

该事件的来源。

`source` 的具体数值参见 <https://developer.android.com/reference/android/view/KeyEvent.html#getSource()>。这些常量中的许多也在此类中以静态常量的形式复现。

### flags

此事件当前的附加标志集合。

这些标志用于表示重复状态等信息。

更多信息参见 <https://developer.android.com/reference/android/view/KeyEvent.html#getFlags()>。

### keyCode

与此按键事件对应的硬件按键代码。

这是被按下的物理键，而不是 Unicode 字符。Unicode 字符请参见 [codePoint]。

更多信息参见 <https://developer.android.com/reference/android/view/KeyEvent.html#getKeyCode()>。

### metaState

此按键事件发生时存在的修饰键状态。

[metaState] 的具体数值参见 <https://developer.android.com/reference/android/view/KeyEvent.html#getMetaState()>。这些常量中的许多也在此类中以静态常量的形式复现。

另请参阅：

- [modifiersPressed]，返回一个映射，记录当前已按下的修饰键及其所在的键盘侧别。
- [isModifierPressed]，用于查看某个特定修饰键是否被按下。
- [isControlPressed]，用于查看 CTRL 键是否被按下。
- [isShiftPressed]，用于查看 SHIFT 键是否被按下。
- [isAltPressed]，用于查看 ALT 键是否被按下。
- [isMetaPressed]，用于查看 META 键是否被按下。

### plainCodePoint

此按键事件所表示的 Unicode 码位（如果有的话），不考虑当前按下的任何修饰键。

如果没有对应的 Unicode 码位，此值为零。

死键以 Unicode 组合字符的形式表示。

这是在 Android 上调用 KeyEvent.getUnicodeChar(0) 得到的结果。

更多信息参见 <https://developer.android.com/reference/android/view/KeyEvent.html#getUnicodeChar(int)>。

### productId

产生该事件的设备的产品 ID。

[productId] 的具体数值参见 <https://developer.android.com/reference/android/view/InputDevice.html#getProductId()>。

### repeatCount

该事件的重复次数。

更多信息参见 <https://developer.android.com/reference/android/view/KeyEvent#getRepeatCount()>。

### scanCode

与此按键事件对应的硬件扫描码 ID。

这些值并不可靠，且因设备而异，因此这类信息主要用于调试。

更多信息参见 <https://developer.android.com/reference/android/view/KeyEvent.html#getScanCode()>。

### vendorId

产生该事件的设备的厂商 ID。

[vendorId] 的具体数值参见 <https://developer.android.com/reference/android/view/InputDevice.html#getVendorId()>。
