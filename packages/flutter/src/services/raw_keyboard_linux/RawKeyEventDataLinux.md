---
title: RawKeyEventDataLinux
slug: RawKeyEventDataLinux-class
---

Linux 平台特定的按键事件数据。

此类已废弃，即将被移除。特定于平台的按键事件数据将不再可用。可用内容参见 [KeyEvent]。

不同的窗口工具包实现可能映射到不同的按键代码。此类会根据提供的 [keyHelper] 使用正确的映射。

另请参阅：

- [RawKeyboard]，它使用此接口来暴露按键数据。

## 构造函数

### new

```dart
const RawKeyEventDataLinux({
  required KeyHelper keyHelper,
  int unicodeScalarValues = 0,
  int scanCode = 0,
  int keyCode = 0,
  int modifiers = 0,
  required bool isDown,
  int? specifiedLogicalKey,
})
```

创建一个 Linux 特定的按键事件数据结构。

## 实例属性

### isDown

此按键事件是按下（true）还是抬起（false）。

### keyCode

此按键事件对应的硬件按键代码。

这是被按下的物理按键，而不是 Unicode 字符。该值可能因所用的窗口工具包不同而有所差异。参见 [KeyHelper]。

### keyHelper

一个辅助类，用于抽象化获取特定工具包映射的过程。

Linux 上并不存在真正意义上的“原生”窗口工具包概念，每种实现（GLFW、GTK、QT 等）都可能有不同的按键代码映射。

### modifiers

使用修饰符标志（Modifier Flags）中值表示的当前修饰键掩码。该值可能因所用的窗口工具包不同而有所差异。参见 [KeyHelper]。

### scanCode

此按键事件对应的硬件扫描代码 ID。

这些值并不可靠，且因设备而异，因此这些信息主要用于调试。

### specifiedLogicalKey

由嵌入层指定的逻辑按键，应使用该值而不是从原始数据推导得出。

GTK 嵌入层会检测键盘布局，并以一种无法从单个按键信息推导出的方式，把某些按键映射到逻辑按键。

这不是原生 GTK 按键事件的一部分。

### unicodeScalarValues

一个整数，包含单次按键产生的最多两个 Unicode 标量值。如果单次按键编码了超过两个值，将触发断言。

这通常是 [keyCode] 在不使用任何修饰键的情况下会产生的字符。对于死键（dead key），这通常是它会添加到字符上的变音符号。默认值为 0，且断言不为 null。
