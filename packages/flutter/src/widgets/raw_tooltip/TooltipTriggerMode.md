---
title: TooltipTriggerMode
slug: TooltipTriggerMode-enum
---

How touch events should trigger a tooltip.

When using a pointer device like a mouse, a tooltip is shown as soon as a pointer hovers over the widget, regardless of the value of [RawTooltip.triggerMode].

A tooltip might also be triggered through other means regardless of this option, such as by calling `ensureTooltipVisible`.

See also:

- [RawTooltip.triggerMode], which uses this enum.

See also:

- [RawTooltip.hoverDelay], which defines the length of time that a pointer must hover over a tooltip's widget before the tooltip will be shown.

## 枚举值

### manual
Tooltip will not be triggered by touch events.

### longPress
Tooltip will be shown after a long press.

See also:

- [GestureDetector.onLongPress], the event that is used for trigger.
- [Feedback.forLongPress], the feedback method called when feedback is enabled.

### tap
Tooltip will be shown after a single tap.

See also:

- [GestureDetector.onTap], the event that is used for trigger.
- [Feedback.forTap], the feedback method called when feedback is enabled.

