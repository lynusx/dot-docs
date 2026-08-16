---
title: GridPaper
slug: GridPaper-class
---

一个绘制由 1 像素宽的直线组成的直角网格的组件。

与 [Stack] 配合使用时，可用于按网格可视化你的布局。

网格的原点（第一条主水平线与第一条主垂直线的交点）位于该组件的左上角。

网格绘制在 [child] 组件之上。

## 构造函数

### new

```dart
const GridPaper({
  Key? key,
  Color color = const Color(0x7FC3E8F3),
  double interval = 100.0,
  int divisions = 2,
  int subdivisions = 5,
  Widget? child,
})
```

创建一个绘制由 1 像素宽的直线组成的直角网格的组件。

## 实例属性

### child

部件树中此组件下方的组件。

{@macro flutter.widgets.ProxyWidget.child}

### color

用于绘制网格线的颜色。

默认值为传统方格纸上常见的浅蓝色。

### divisions

每个主网格单元内的主要分割数。

这是每个 [interval] 内主要分割的数量，包括主网格线本身。

第一条之后的线宽为半个逻辑像素。

如果将其设为 2（默认值），那么在每个 [interval] 内，左侧会有一条 1 像素的线，中间是一条半像素的线，右侧是一条 1 像素的线（右侧这条线同时也是下一个 [interval] 左侧的 1 像素线）。

### interval

网格中主线之间的距离，单位为逻辑像素。

每条主线的宽度为 1 逻辑像素。

### subdivisions

每个主要分割内部的次要分割数，包括主要分割本身。

如果 [subdivisions] 为 5（默认值），意味着每条主要（[divisions]）线之间会有四条线。

第一条之后的次要分割线宽度为四分之一逻辑像素。
