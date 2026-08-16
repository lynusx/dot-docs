---
title: ScrollIncrementDetails
slug: ScrollIncrementDetails-class
---

一个详情对象，描述了向 [ScrollIncrementCalculator] 函数请求的滚动增量类型，以及该可滚动组件当前的度量信息。

## 构造函数

### new

```dart
const ScrollIncrementDetails({
  required ScrollIncrementType type,
  required ScrollMetrics metrics,
})
```

[ScrollIncrementDetails] 的 const 构造函数。

## 实例属性

### metrics

正在滚动的可滚动组件当前的度量信息。

### type

本次滚动的类型（例如行、页等）。

{@macro flutter.widgets.ScrollIncrementType.intent}
