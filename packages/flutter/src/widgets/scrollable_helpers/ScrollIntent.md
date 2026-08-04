---
title: ScrollIntent
slug: ScrollIntent-class
---

An [Intent] that represents scrolling the nearest scrollable by an amount appropriate for the [type] specified.

The actual amount of the scroll is determined by the [Scrollable.incrementCalculator], or by its defaults if that is not specified.

## 构造函数

### new

```dart
const ScrollIntent({
  required AxisDirection direction,
  ScrollIncrementType type = ScrollIncrementType.line,
})
```

Creates a const [ScrollIntent] that requests scrolling in the given [direction], with the given [type].

## 实例属性

### direction
The direction in which to scroll the scrollable containing the focused widget.

### type
The type of scrolling that is intended.

