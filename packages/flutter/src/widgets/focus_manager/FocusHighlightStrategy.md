---
title: FocusHighlightStrategy
slug: FocusHighlightStrategy-enum
---

An enum to describe how the current value of [FocusManager.highlightMode] is determined. The strategy is set on [FocusManager.highlightStrategy].

## 枚举值

### automatic
Automatic switches between the various highlight modes based on the last kind of input that was received. This is the default.

### alwaysTouch
[FocusManager.highlightMode] always returns [FocusHighlightMode.touch].

### alwaysTraditional
[FocusManager.highlightMode] always returns [FocusHighlightMode.traditional].

