---
title: ModifierKey
slug: ModifierKey-enum
---

描述当前所按修饰键类型的枚举。

此枚举已废弃，即将被移除。目前没有计划提供直接替代方案，因为一旦 [RawKeyEvent] 及相关 API 被移除，此枚举也就不再需要了。

另请参阅：

- [RawKeyEventData.isModifierPressed]，接受此枚举作为参数。

## 枚举值

### controlModifier

CTRL 修饰键。

通常有两个。

### shiftModifier

SHIFT 修饰键。

通常有两个。

### altModifier

ALT 修饰键。

通常有两个。

### metaModifier

META 修饰键。

通常有两个。例如，在 Windows 上是 Windows 键（⊞），在 macOS 和 iOS 上是 Command 键（⌘），在 Android 上是搜索键（🔍）。

### capsLockModifier

CAPS LOCK（大写锁定）修饰键。

通常只有一个。仅在大写锁定处于开启状态时才显示为“已按下”：在该模式被启用时的一次松开事件中显示，在启用状态下的每次按键中显示，在该模式被关闭时的一次按下事件中显示。

### numLockModifier

NUM LOCK（数字锁定）修饰键。

通常只有一个。仅在数字锁定处于开启状态时才显示为“已按下”：在该模式被启用时的一次松开事件中显示，在启用状态下的每次按键中显示，在该模式被关闭时的一次按下事件中显示。

### scrollLockModifier

SCROLL LOCK（滚动锁定）修饰键。

通常只有一个。仅在滚动锁定处于开启状态时才显示为“已按下”：在该模式被启用时的一次松开事件中显示，在启用状态下的每次按键中显示，在该模式被关闭时的一次按下事件中显示。

### functionModifier

FUNCTION（Fn）修饰键。

通常只有一个。

### symbolModifier

SYMBOL 修饰键。

通常只有一个。
