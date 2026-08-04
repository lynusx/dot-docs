---
title: TickerModeData
slug: TickerModeData-class
---

Immutable compound values that describe the effective ticker behavior for a subtree.

Instances of this class are produced by [TickerMode.valuesOf] and [TickerMode.getValuesNotifier] and reflect the values that apply at a given location in the widget tree after taking ancestor [TickerMode] widgets into account.

Semantics of the fields:
- [enabled]: A ticker is considered enabled only if all ancestor [TickerMode.enabled] values and the local [TickerMode.enabled] are true (logical AND). When false, tickers are muted (time still elapses but callbacks are not invoked).
- [forceFrames]: When true, tickers in the subtree request frames using [SchedulerBinding.scheduleForcedFrame] while active. This value is combined across ancestors using logical OR, so any ancestor requesting forced frames enables it for the subtree.

For most widgets, reading these values is unnecessary; mixins such as [SingleTickerProviderStateMixin] and [TickerProviderStateMixin] apply them automatically to the [Ticker]s they vend. Use this class when you need to observe or react to ticker policy explicitly.

## 构造函数

### new

```dart
const TickerModeData({required bool enabled, required bool forceFrames})
```

Creates a [TickerModeData].

## 静态属性

### fallback
Fallback values used when there is no ancestor [TickerMode].

This corresponds to tickers being enabled and not forcing frames.

## 实例属性

### enabled
Whether tickers are enabled (not muted) for the subtree.

Effective value is the logical AND of all ancestor and local [TickerMode.enabled] values.

### forceFrames
Whether tickers should request forced frames while active.

Effective value is the logical OR of all ancestor and local [TickerMode.forceFrames] values. Forcing frames may increase battery usage, so use sparingly.

