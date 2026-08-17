---
title: ThreePointCubic
slug: ThreePointCubic-class
---

一个由两条共享公共中心点的曲线组成的三次多项式。

该曲线经过三个点：(0,0)、[midpoint] 以及 (1,1)。

[Curves] 类中包含一条使用此类定义的曲线：[Curves.easeInOutCubicEmphasized]。

[ThreePointCubic] 类实现的是三阶贝塞尔曲线，其中两条曲线共享一个曲线会经过的内部 [midpoint]。如果中间点周围的控制点（[b1] 和 [a2]）与该中间点不共线，那么曲线的导数会在共享的中间点处出现不连续（即出现尖点）。

另请参阅：

- [Curves]，其中提供了更多预定义曲线。
- [Cubic]，定义单个三次多项式。
- [CatmullRomCurve]，一条经过特定值的曲线。

## 构造函数

### new

```dart
const ThreePointCubic(
  Offset a1,
  Offset b1,
  Offset midpoint,
  Offset a2,
  Offset b2,
)
```

创建两条共享公共控制点的三次曲线。

比起创建新实例，更推荐使用 [Curves] 中已提供的常见三点三次曲线。

这些参数对应两条曲线的控制点，包括 [midpoint]，但不包括 (0,0) 和 (1,1) 这两个固定不变的隐含端点。

## 实例属性

### a1

第一条曲线第一个控制点的坐标。

经过点 (0, 0) 和该控制点的直线，在点 (0, 0) 处与曲线相切。

### a2

第二条曲线第一个控制点的坐标。

经过 [midpoint] 和该控制点的直线，在曲线逼近 [midpoint] 时与曲线相切。

### b1

第一条曲线第二个控制点的坐标。

经过 [midpoint] 和该控制点的直线，在曲线逼近 [midpoint] 时与曲线相切。

### b2

第二条曲线第二个控制点的坐标。

经过点 (1, 1) 和该控制点的直线，在点 (1, 1) 处与曲线相切。

### midpoint

共享中间点的坐标。

该曲线会经过此点。如果此中间点周围的控制点（[b1] 和 [a2]）与该点不共线，那么曲线的导数会在此点处出现不连续（即出现尖点）。
