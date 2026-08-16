---
title: PositionedDirectional
slug: PositionedDirectional-class
---

一个控制 [Stack] 中某个子组件定位方式、且不局限于特定 [TextDirection] 的组件。

会使用环境中的 [Directionality] 来确定 [start] 位于左侧还是右侧。

[PositionedDirectional] 组件必须是 [Stack] 的后代，并且从 [PositionedDirectional] 组件到其所在的 [Stack] 之间的路径上，只能包含 [StatelessWidget] 或 [StatefulWidget]（不能包含其他类型的组件，比如 [RenderObjectWidget]）。

如果一个组件被 [PositionedDirectional] 包裹，那么它就是其 [Stack] 中一个_已定位（positioned）_的组件。如果 [top] 属性非 null，该子组件的顶边会被定位在距 stack 组件顶部 [top] 个布局单位处。[start]、[bottom] 和 [end] 属性的作用类似。

如果 [top] 和 [bottom] 属性都非 null，那么子组件将被强制具有恰好满足这两项约束所需的高度。类似地，将 [start] 和 [end] 属性设为非 null 值，会强制子组件具有特定的宽度。另外，也可以使用 [width] 和 [height] 属性来给出尺寸，并搭配一个对应的位置属性（例如 [top] 与 [height]）。

另请参阅：

- [Positioned]，它以视觉方式（左/右）指定组件的位置。
- [Positioned.directional]，它同样使用 [start] 和 [end] 来指定组件的水平位置，但需要显式指定 [TextDirection]。
- [AnimatedPositionedDirectional]，每当给定的位置发生变化时，它会自动在给定时长内过渡子组件的位置。

## 构造函数

### new

```dart
const PositionedDirectional({
  Key? key,
  double? start,
  double? top,
  double? end,
  double? bottom,
  double? width,
  double? height,
  required Widget child,
})
```

创建一个控制 [Stack] 中某个子组件定位方式的组件。

三个水平方向的值（`start`、`end`、[width]）中只能设置两个，三个垂直方向的值（[top]、[bottom]、[height]）中也只能设置两个。在每种情况下，三者中至少要有一个为 null。

另请参阅：

- [Positioned.directional]，它同样使用 [start] 和 [end] 来指定组件的水平位置，但需要显式指定 [TextDirection]。

## 实例属性

### bottom

子组件底边相对于 stack 底部的内缩距离。

三个垂直方向的值（[top]、[bottom]、[height]）中只能设置两个。第三个必须为 null。

### child

该组件在组件树中的下一级组件。

{@macro flutter.widgets.ProxyWidget.child}

### end

子组件尾边相对于 stack 尾边的内缩距离。

三个水平方向的值（[start]、[end]、[width]）中只能设置两个。第三个必须为 null。

### height

子组件的高度。

三个垂直方向的值（[top]、[bottom]、[height]）中只能设置两个。第三个必须为 null。

### start

子组件首边相对于 stack 首边的内缩距离。

三个水平方向的值（[start]、[end]、[width]）中只能设置两个。第三个必须为 null。

### top

子组件顶边相对于 stack 顶部的内缩距离。

三个垂直方向的值（[top]、[bottom]、[height]）中只能设置两个。第三个必须为 null。

### width

子组件的宽度。

三个水平方向的值（[start]、[end]、[width]）中只能设置两个。第三个必须为 null。
