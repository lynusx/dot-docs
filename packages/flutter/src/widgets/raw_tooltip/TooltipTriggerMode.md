---
title: TooltipTriggerMode
slug: TooltipTriggerMode-enum
---

触摸事件应如何触发提示框（tooltip）。

当使用鼠标等指针设备时，一旦指针悬停在组件上，提示框就会显示，与 [RawTooltip.triggerMode] 的值无关。

无论此选项如何设置，提示框也可能通过其他方式被触发，例如调用 `ensureTooltipVisible`。

另请参阅：

- [RawTooltip.triggerMode]，它使用了此枚举。

另请参阅：

- [RawTooltip.hoverDelay]，它定义了指针必须在提示框组件上悬停多长时间才会显示该提示框。

## 枚举值

### manual

提示框不会被触摸事件触发。

### longPress

提示框会在长按后显示。

另请参阅：

- [GestureDetector.onLongPress]，用于触发的事件。
- [Feedback.forLongPress]，启用反馈时调用的反馈方法。

### tap

提示框会在单击后显示。

另请参阅：

- [GestureDetector.onTap]，用于触发的事件。
- [Feedback.forTap]，启用反馈时调用的反馈方法。
