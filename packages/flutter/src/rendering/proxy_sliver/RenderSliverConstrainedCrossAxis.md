---
title: RenderSliverConstrainedCrossAxis
slug: RenderSliverConstrainedCrossAxis-class
---

Applies a cross-axis constraint to its sliver child.

This render object takes a [maxExtent] parameter and uses the smaller of [maxExtent] and the parent's [SliverConstraints.crossAxisExtent] as the cross axis extent of the [SliverConstraints] passed to the sliver child.

## 构造函数

### new

```dart
RenderSliverConstrainedCrossAxis({required double maxExtent})
```

Creates a render object that constrains the cross axis extent of its sliver child.

The [maxExtent] parameter must be nonnegative.

## 实例属性

### maxExtent
no setter
The cross axis extent to apply to the sliver child.

This value must be nonnegative.

