---
title: FocusHighlightStrategy
slug: FocusHighlightStrategy-enum
---

一个用于描述如何确定 [FocusManager.highlightMode] 当前值的枚举。该策略是在 [FocusManager.highlightStrategy] 上设置的。

## 枚举值

### automatic

根据最近一次收到的输入类型自动在各种高亮模式之间切换。这是默认值。

### alwaysTouch

[FocusManager.highlightMode] 始终返回 [FocusHighlightMode.touch]。

### alwaysTraditional

[FocusManager.highlightMode] 始终返回 [FocusHighlightMode.traditional]。
