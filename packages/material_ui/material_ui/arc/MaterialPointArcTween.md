---
title: MaterialPointArcTween
slug: MaterialPointArcTween-class
---

一个 [Tween]，沿圆弧对 [Offset] 进行插值。

此类特化了 [Tween<Offset>] 的插值方式：中间点不再沿直线移动，而是按照符合 Material Design 设计原则的方式沿圆弧移动。

圆弧的半径与包含 [begin] 和 [end] 两点的边界框有关。如果边界框的高度大于宽度，则圆心会与终点在水平方向上对齐；否则圆心会与起点对齐。圆弧的扫掠角始终小于或等于 90 度。

另请参阅：

- [Tween]，了解如何使用插值对象。
- [MaterialRectArcTween]，将此概念扩展到对 [Rect] 进行插值。

## 构造函数

### new

```dart
MaterialPointArcTween({super.begin, super.end})
```

创建一个用于沿圆弧对 [Offset] 进行动画处理的 [Tween]。

在此 tween 首次使用之前，[begin] 和 [end] 属性必须为非空；如果这些值将在之后填入，构造函数的参数可以为 null。

## 实例属性

### beginAngle

no setter
圆弧扫掠的起始角度，以弧度为单位，从 x 轴正方向开始测量。角度为正表示顺时针方向。

如果 [begin] 和 [end] 在水平或垂直方向上对齐，或者两者之一为 null，则此值为 null。

### center

no setter
圆弧的圆心；如果 [begin] 和 [end] 在水平或垂直方向上对齐，或者两者之一为 null，则为 null。

### endAngle

no setter
圆弧扫掠的终止角度，以弧度为单位，从 x 轴正方向开始测量。角度为正表示顺时针方向。

如果 [begin] 和 [end] 在水平或垂直方向上对齐，或者两者之一为 null，则此值为 null。

### radius

no setter
圆弧的半径；如果 [begin] 和 [end] 在水平或垂直方向上对齐，或者两者之一为 null，则为 null。
