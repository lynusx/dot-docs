---
title: RenderFractionallySizedOverflowBox
slug: RenderFractionallySizedOverflowBox-class
---

将其子组件的尺寸调整为可用总空间的一部分。

对于宽度和高度这两个维度，此渲染对象都会对其子组件施加一个紧约束（tight constraint），该约束是它从父级在对应轴上获得的最大约束的一个倍数（通常小于 1.0）。如果给定轴的因子为 null，则改为直接传递来自父级的约束。

然后，它会尝试将自身尺寸调整为其子组件的尺寸。在无法这样做时（例如，如果来自父级的约束本身就是紧约束），子组件会根据 [alignment] 进行对齐。

## 构造函数

### new

```dart
RenderFractionallySizedOverflowBox({
  RenderBox? child,
  double? widthFactor,
  double? heightFactor,
  AlignmentGeometry alignment,
  TextDirection? textDirection,
})
```

创建一个将其子组件的尺寸调整为可用总空间一部分的渲染盒（render box）。

如果非 null，[widthFactor] 和 [heightFactor] 参数必须为非负数。

如果 [alignment] 与方向相关，则 [textDirection] 不能为 null。

## 实例属性

### heightFactor

无设置器（setter）
如果非 null，表示要使用的传入高度的因子。

如果非 null，会给子组件一个紧高度约束，该约束等于传入的最大宽度约束乘以此因子。如果为 null，则给子组件传入的宽度约束。

### widthFactor

无设置器（setter）
如果非 null，表示要使用的传入宽度的因子。

如果非 null，会给子组件一个紧宽度约束，该约束等于传入的最大宽度约束乘以此因子。如果为 null，则给子组件传入的宽度约束。
