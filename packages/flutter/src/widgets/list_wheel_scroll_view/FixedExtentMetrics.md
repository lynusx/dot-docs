---
title: FixedExtentMetrics
slug: FixedExtentMetrics-class
---

用于固定项大小的滚动视图的 [ScrollPosition] 度量信息。

这些度量信息可以从诸如带有 [FixedExtentScrollController] 的 [ListWheelScrollView] 之类的滚动视图所生成的 [ScrollNotification] 中获取，暴露了当前的 [itemIndex] 以及滚动视图的范围。

`FixedExtent` 指的是可滚动项具有相同大小这一事实。这与父类名 [FixedScrollMetrics] 中的 `Fixed` 含义不同，后者指的是其不可变性。

## 构造函数

### new

```dart
FixedExtentMetrics({
  required double? minScrollExtent,
  required double? maxScrollExtent,
  required double? pixels,
  required double? viewportDimension,
  required AxisDirection axisDirection,
  required int itemIndex,
  required double devicePixelRatio,
})
```

创建与 [ListWheelScrollView] 关联的不可变数值快照。

## 实例属性

### itemIndex

滚动视图当前选中项的索引。
