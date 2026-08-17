---
title: RenderListBody
slug: RenderListBody-class
---

沿给定的轴依次显示其子级，并强制它们在另一轴方向上与父级的尺寸一致。

该布局算法沿主轴（水平或垂直）线性排列其子级。在交叉轴方向上，子级会被拉伸以匹配该盒子的交叉轴范围。在主轴方向上，子级会获得无限空间，该盒子会在主轴方向上扩展以容纳所有子级。由于 [RenderListBody] 盒子会在主轴方向上扩展，因此必须在主轴方向上给予它们无限空间，通常是将其置于一个滚动方向与该盒子主轴一致的视口中。

## 构造函数

### new

```dart
RenderListBody({
  List<RenderBox>? children,
  AxisDirection axisDirection = AxisDirection.down,
})
```

创建一个沿给定轴依次排列其子级的渲染对象。

默认情况下，子级沿垂直轴排列。

## 实例属性

### axisDirection

no setter
子级排列所沿的方向。

例如，如果 [axisDirection] 为 [AxisDirection.down]，每个子级都会垂直地依次排列在下一个子级下方。

### mainAxis

no setter
与当前 [axisDirection] 对应的轴（水平或垂直）。
