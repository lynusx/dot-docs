---
title: KeyEventResult
slug: KeyEventResult-enum
---

一个枚举，描述由 [FocusOnKeyCallback] 或 [FocusOnKeyEventCallback] 处理的按键事件应如何被处理。

## 枚举值

### handled

该按键事件已被处理，不应再传播给其他按键事件处理器。

### ignored

该按键事件未被处理，应继续传播给其他按键事件处理器，甚至包括非 Flutter 的处理器。

### skipRemainingHandlers

该按键事件未被处理，但不应再传播给其他按键事件处理器。

它会被返回给平台嵌入层，以便传播给平台上的文本框和非 Flutter 的按键事件处理器。
