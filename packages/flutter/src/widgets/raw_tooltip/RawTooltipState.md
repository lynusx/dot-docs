---
title: RawTooltipState
slug: RawTooltipState-class
---

包含一个 [RawTooltip] 的状态。

此类可用于以编程方式显示 [RawTooltip]。参阅 [ensureTooltipVisible] 方法。

## 实例方法

### ensureTooltipVisible

```dart
bool ensureTooltipVisible()
```

{@template flutter.widgets.RawTooltipState.ensureTooltipVisible}
如果提示框尚未显示，则将其显示出来。

通过此方法使提示框可见后，它不会在 [RawTooltip.hoverDelay] 之后自动关闭，直到用户将其关闭/重新触发，或调用了 [RawTooltip.dismissAllToolTips]。

当提示框不应显示或提示框已经可见时，返回 `false`。
{@endtemplate}
