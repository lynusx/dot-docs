---
title: GtkKeyHelper
slug: GtkKeyHelper-class
---

使用 GTK 特有按键映射的辅助类。

此类已废弃，即将被移除。特定于平台的按键事件数据将不再可用，可用内容请参见 [KeyEvent]。

## 静态属性

### modifierCapsLock

此掩码用于检查 [RawKeyEventDataLinux.modifiers] 字段，判断 CAPS LOCK 修饰键是否处于开启状态。

{@macro flutter.services.GtkKeyHelper.modifierShift}

### modifierControl

此掩码用于检查 [RawKeyEventDataLinux.modifiers] 字段，判断是否有一个 CTRL 修饰键被按下。

{@macro flutter.services.GtkKeyHelper.modifierShift}

### modifierMeta

此掩码用于检查 [RawKeyEventDataLinux.modifiers] 字段，判断是否有一个 Meta（SUPER）修饰键被按下。

{@macro flutter.services.GtkKeyHelper.modifierShift}

### modifierMod1

此掩码用于检查 [RawKeyEventDataLinux.modifiers] 字段，判断第一个修饰键是否被按下（通常映射到 alt）。

{@macro flutter.services.GtkKeyHelper.modifierShift}

### modifierMod2

此掩码用于检查 [RawKeyEventDataLinux.modifiers] 字段，判断第二个修饰键是否被按下（假定映射到 num lock）。

{@macro flutter.services.GtkKeyHelper.modifierShift}

### modifierShift

此掩码用于检查 [RawKeyEventDataLinux.modifiers] 字段，判断是否有一个 SHIFT 修饰键被按下。

{@template flutter.services.GtkKeyHelper.modifierShift}
如果需要自行解码 [RawKeyEventDataLinux.modifiers] 字段，可以使用此值；但如果只是想知道某个修饰键是否被按下，使用 [isModifierPressed] 会容易得多。在 GTK 上尤其如此，因为它的 modifiers 不包含当前按键事件带来的影响。
{@endtemplate}
