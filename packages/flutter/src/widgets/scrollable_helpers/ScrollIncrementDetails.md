---
title: ScrollIncrementDetails
slug: ScrollIncrementDetails-class
---

A details object that describes the type of scroll increment being requested of a [ScrollIncrementCalculator] function, as well as the current metrics for the scrollable.

## 构造函数

### new

```dart
const ScrollIncrementDetails({
  required ScrollIncrementType type,
  required ScrollMetrics metrics,
})
```

A const constructor for a [ScrollIncrementDetails].

## 实例属性

### metrics
The current metrics of the scrollable that is being scrolled.

### type
The type of scroll this is (e.g. line, page, etc.).

{@macro flutter.widgets.ScrollIncrementType.intent}

