---
title: KeyboardSide
slug: KeyboardSide-enum
---

描述某个按键位于键盘哪一侧的枚举，用于区分具体按下的是哪个键（例如左侧还是右侧的 SHIFT 键）。

此枚举已废弃，即将被移除。目前没有计划提供直接替代方案，因为一旦 [RawKeyEvent] 及相关 API 被移除，此枚举也就不再需要了。

另请参阅：

- [RawKeyEventData.isModifierPressed]，接受此枚举作为参数。

## 枚举值

### any

只要按下左侧、右侧或两侧的该键，均匹配。

### left

匹配该键的左侧版本。

### right

匹配该键的右侧版本。

### all

匹配左右两侧的该键被同时按下的情况。
