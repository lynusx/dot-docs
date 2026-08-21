---
title: MaterialRectCenterArcTween
slug: MaterialRectCenterArcTween-class
---

一个 [Tween]，通过让 [Rect] 沿圆弧从 [begin] 的 [Rect.center] 移动到 [end] 的 [Rect.center]，同时对矩形的宽度和高度进行插值。

在矩形从 [begin] 变形到 [end] 的过程中，定义其插值中心所沿路径的是一个 [MaterialPointArcTween]。

另请参阅：

- [MaterialRectArcTween]，一个 [Tween]，通过让 [Rect] 的对角沿圆弧移动来对其进行插值。
- [Tween]，了解如何使用插值对象。
- [MaterialPointArcTween]，对 [Offset] 进行插值的对应类。
- [RectTween]，执行线性矩形插值。
- [Hero.createRectTween]，可用于指定定义 Hero 动画路径的 tween。

## 构造函数

### new

```dart
MaterialRectCenterArcTween({super.begin, super.end})
```

创建一个用于沿圆弧对 [Rect] 进行动画处理的 [Tween]。

在此 tween 首次使用之前，[begin] 和 [end] 属性必须为非空；如果这些值将在之后填入，构造函数的参数可以为 null。

## 实例属性

### centerArc

no setter
如果 [begin] 和 [end] 均为非空，则返回一个 tween，沿 [begin] 的 [Rect.center] 与 [end] 的 [Rect.center] 之间的圆弧进行插值。
