---
title: MaterialRectArcTween
slug: MaterialRectArcTween-class
---

一个 [Tween]，通过让 [Rect] 的对角沿圆弧移动来对其进行插值。

此类特化了 [Tween<Rect>] 的插值方式：矩形不再线性放大或缩小，而是让其对角按照符合 Material Design 设计原则的方式沿圆弧移动。

具体来说，对角线方向与整体动画方向最接近的矩形角点，会沿着由 [MaterialPointArcTween] 定义的圆弧移动。

另请参阅：

- [MaterialRectCenterArcTween]，沿起点与终点 [Rect] 中心之间的圆弧对矩形进行插值。
- [Tween]，了解如何使用插值对象。
- [MaterialPointArcTween]，对 [Offset] 进行插值的对应类。
- [RectTween]，执行线性矩形插值。
- [Hero.createRectTween]，可用于指定定义 Hero 动画路径的 tween。

## 构造函数

### new

```dart
MaterialRectArcTween({super.begin, super.end})
```

创建一个用于沿圆弧对 [Rect] 进行动画处理的 [Tween]。

在此 tween 首次使用之前，[begin] 和 [end] 属性必须为非空；如果这些值将在之后填入，构造函数的参数可以为 null。

## 实例属性

### beginArc

no setter
对应 [begin]、[end] 矩形角点中引导动画的那一条路径。

### endArc

no setter
对应 [begin]、[end] 矩形角点中跟随动画的那一条路径。
