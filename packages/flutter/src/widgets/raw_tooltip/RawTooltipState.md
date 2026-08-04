---
title: RawTooltipState
slug: RawTooltipState-class
---

Contains the state for a [RawTooltip].

This class can be used to programmatically show the [RawTooltip]. See the [ensureTooltipVisible] method.

## 实例方法

### ensureTooltipVisible

```dart
bool ensureTooltipVisible()
```

{@template flutter.widgets.RawTooltipState.ensureTooltipVisible}
Shows the tooltip if it is not already visible.

After made visible by this method, the tooltip does not automatically dismiss after [RawTooltip.hoverDelay] until the user dismisses/re-triggers it, or [RawTooltip.dismissAllToolTips] is called.

Returns `false` when the tooltip shouldn't be shown or when the tooltip was already visible.
{@endtemplate}

