---
title: ScrollIntent
slug: ScrollIntent-class
---

一种 [Intent]，表示按指定 [type] 对应的量来滚动最近的可滚动组件。

滚动的实际数量由 [Scrollable.incrementCalculator] 决定；如果未指定，则使用其默认值。

## 构造函数

### new

```dart
const ScrollIntent({
  required AxisDirection direction,
  ScrollIncrementType type = ScrollIncrementType.line,
})
```

创建一个 const [ScrollIntent]，请求以给定的 [type] 沿给定的 [direction] 滚动。

## 实例属性

### direction

包含聚焦组件的可滚动组件应滚动的方向。

### type

本次滚动意图的类型。
