---
title: RenderPositionedBox
slug: RenderPositionedBox-class
---

使用 [AlignmentGeometry] 定位其子组件。

例如，要将一个盒子对齐到右下角，可以给这个盒子传入一个比子组件的自然尺寸更大的紧约束（tight constraint），并将对齐方式设置为 [Alignment.bottomRight]。

默认情况下，会在两个轴上都调整为尽可能大的尺寸。如果某个轴没有约束，则会在该方向上调整为适合子组件尺寸的大小。使用 widthFactor 和 heightFactor 可以在所有情况下强制采用后一种行为。

## 构造函数

### new

```dart
RenderPositionedBox({
  RenderBox? child,
  double? widthFactor,
  double? heightFactor,
  AlignmentGeometry alignment,
  TextDirection? textDirection,
})
```

创建一个用于定位其子组件的渲染对象。

## 实例属性

### heightFactor

无设置器（setter）
如果非 null，将其高度设置为子组件高度乘以此因子。

该值可以大于或小于 1.0，但必须为正数。

### widthFactor

无设置器（setter）
如果非 null，将其宽度设置为子组件宽度乘以此因子。

该值可以大于或小于 1.0，但必须为正数。
