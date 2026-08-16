---
title: Positioned
slug: Positioned-class
---

一个控制 [Stack] 中某个子组件定位方式的组件。

[Positioned] 组件必须是 [Stack] 的后代，并且从 [Positioned] 组件到其所在的 [Stack] 之间的路径上，只能包含 [StatelessWidget] 或 [StatefulWidget]（不能包含其他类型的组件，比如 [RenderObjectWidget]）。

{@youtube 560 315 https://www.youtube.com/watch?v=EgtPleVwxBQ}

如果一个组件被 [Positioned] 包裹，那么它就是其 [Stack] 中一个_已定位（positioned）_的组件。如果 [top] 属性非 null，该子组件的顶边会被定位在距 stack 组件顶部 [top] 个布局单位处。[right]、[bottom] 和 [left] 属性的作用类似。

如果 [top] 和 [bottom] 属性都非 null，那么子组件将被强制具有恰好满足这两项约束所需的高度。类似地，将 [right] 和 [left] 属性设为非 null 值，会强制子组件具有特定的宽度。另外，也可以使用 [width] 和 [height] 属性来给出尺寸，并搭配一个对应的位置属性（例如 [top] 与 [height]）。

如果某一轴上的三个值都为 null，则使用 [Stack.alignment] 属性来定位该子组件。

如果全部六个值都为 null，则该子组件是一个未定位（non-positioned）的子组件。[Stack] 仅使用未定位的子组件来确定自身大小。

另请参阅：

- [AnimatedPositioned]，每当给定的位置发生变化时，它会自动在给定时长内过渡子组件的位置。
- [PositionedTransition]，它使用提供的 [Animation] 在给定时长内过渡子组件位置的变化。
- [PositionedDirectional]，它会感知环境中的 [Directionality]。

## 构造函数

### new

```dart
const Positioned({
  Key? key,
  double? left,
  double? top,
  double? right,
  double? bottom,
  double? width,
  double? height,
  required Widget child,
})
```

创建一个控制 [Stack] 中某个子组件定位方式的组件。

三个水平方向的值（[left]、[right]、[width]）中只能设置两个，三个垂直方向的值（[top]、[bottom]、[height]）中也只能设置两个。在每种情况下，三者中至少要有一个为 null。

另请参阅：

- [Positioned.directional]，它使用 `start` 和 `end`（而不是 `left` 和 `right`）来指定组件的水平位置。
- [PositionedDirectional]，它与 [Positioned.directional] 类似，但会感知环境中的 [Directionality]。

### directional

```dart
Positioned.directional({
  Key? key,
  required TextDirection textDirection,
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

如果 `textDirection` 为 [TextDirection.rtl]，则 `start` 参数会用作 [right] 属性，`end` 参数会用作 [left] 属性。否则，如果 `textDirection` 为 [TextDirection.ltr]，则 `start` 参数会用作 [left] 属性，`end` 参数会用作 [right] 属性。

另请参阅：

- [PositionedDirectional]，它会感知环境中的 [Directionality]。

### fill

```dart
const Positioned.fill({
  Key? key,
  double? left = 0.0,
  double? top = 0.0,
  double? right = 0.0,
  double? bottom = 0.0,
  required Widget child,
})
```

创建一个 Positioned 对象，除非另行传入取值，否则 [left]、[top]、[right] 和 [bottom] 都会被设为 0.0。

### fromRect

```dart
Positioned.fromRect({Key? key, required Rect rect, required Widget child})
```

根据给定的 [Rect] 中的值创建一个 Positioned 对象。

这会根据给定的 [Rect] 设置 [left]、[top]、[width] 和 [height] 属性。[right] 和 [bottom] 属性会被设为 null。

### fromRelativeRect

```dart
Positioned.fromRelativeRect({
  Key? key,
  required RelativeRect rect,
  required Widget child,
})
```

根据给定的 [RelativeRect] 中的值创建一个 Positioned 对象。

这会根据给定的 [RelativeRect] 设置 [left]、[top]、[right] 和 [bottom] 属性。[height] 和 [width] 属性会被设为 null。

## 实例属性

### bottom

子组件底边相对于 stack 底部的内缩距离。

三个垂直方向的值（[top]、[bottom]、[height]）中只能设置两个。第三个必须为 null。

如果三者都为 null，则使用 [Stack.alignment] 在垂直方向上定位该子组件。

### height

子组件的高度。

三个垂直方向的值（[top]、[bottom]、[height]）中只能设置两个。第三个必须为 null。

如果三者都为 null，则使用 [Stack.alignment] 在垂直方向上定位该子组件。

### left

子组件左边相对于 stack 左侧的内缩距离。

三个水平方向的值（[left]、[right]、[width]）中只能设置两个。第三个必须为 null。

如果三者都为 null，则使用 [Stack.alignment] 在水平方向上定位该子组件。

### right

子组件右边相对于 stack 右侧的内缩距离。

三个水平方向的值（[left]、[right]、[width]）中只能设置两个。第三个必须为 null。

如果三者都为 null，则使用 [Stack.alignment] 在水平方向上定位该子组件。

### top

子组件顶边相对于 stack 顶部的内缩距离。

三个垂直方向的值（[top]、[bottom]、[height]）中只能设置两个。第三个必须为 null。

如果三者都为 null，则使用 [Stack.alignment] 在垂直方向上定位该子组件。

### width

子组件的宽度。

三个水平方向的值（[left]、[right]、[width]）中只能设置两个。第三个必须为 null。

如果三者都为 null，则使用 [Stack.alignment] 在水平方向上定位该子组件。
