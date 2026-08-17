---
title: GLFWKeyHelper
slug: GLFWKeyHelper-class
---

使用 GLFW 特有按键映射的辅助类。

此类已废弃，即将被移除。特定于平台的按键事件数据将不再可用，可用内容请参见 [KeyEvent]。

## 静态属性

### modifierAlt

此掩码用于检查 [RawKeyEventDataLinux.modifiers] 字段，判断是否有一个 ALT 修饰键被按下。

{@macro flutter.services.GLFWKeyHelper.modifierCapsLock}

### modifierCapsLock

此掩码用于检查 [RawKeyEventDataLinux.modifiers] 字段，判断 CAPS LOCK 修饰键是否处于开启状态。

{@template flutter.services.GLFWKeyHelper.modifierCapsLock}
如果需要自行解码 [RawKeyEventDataLinux.modifiers] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。在 GLFW 上尤其如此，因为它的 modifiers 不包含当前按键事件带来的影响。
{@endtemplate}

### modifierControl

此掩码用于检查 [RawKeyEventDataLinux.modifiers] 字段，判断是否有一个 CTRL 修饰键被按下。

{@macro flutter.services.GLFWKeyHelper.modifierCapsLock}

### modifierMeta

此掩码用于检查 [RawKeyEventDataLinux.modifiers] 字段，判断是否有一个 Meta（SUPER）修饰键被按下。

{@macro flutter.services.GLFWKeyHelper.modifierCapsLock}

### modifierNumericPad

此掩码用于检查 [RawKeyEventDataLinux.modifiers] 字段，判断数字小键盘上是否有任意键被按下。

{@macro flutter.services.GLFWKeyHelper.modifierCapsLock}

### modifierShift

此掩码用于检查 [RawKeyEventDataLinux.modifiers] 字段，判断是否有一个 SHIFT 修饰键被按下。

{@macro flutter.services.GLFWKeyHelper.modifierCapsLock}
