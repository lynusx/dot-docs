---
title: Flexible
slug: Flexible-class
---

一个控制 [Row]、[Column] 或 [Flex] 中某个子组件如何伸缩（flex）的组件。

使用 [Flexible] 组件，可以让 [Row]、[Column] 或 [Flex] 中的某个子组件具有沿主轴方向（例如 [Row] 的水平方向，或 [Column] 的垂直方向）扩展以填满可用空间的弹性，但与 [Expanded] 不同的是，[Flexible] 不要求子组件必须填满可用空间。

[Flexible] 组件必须是 [Row]、[Column] 或 [Flex] 的后代，并且从 [Flexible] 组件到其所在的 [Row]、[Column] 或 [Flex] 之间的路径上，只能包含 [StatelessWidget] 或 [StatefulWidget]（不能包含其他类型的组件，比如 [RenderObjectWidget]）。

{@youtube 560 315 https://www.youtube.com/watch?v=CI7x0mAZiY0}

另请参阅：

- [Expanded]，它会强制子组件扩展以填满可用空间。
- [Spacer]，一个占据与其 flex 值成比例空间的组件。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const Flexible({
  Key? key,
  int flex = 1,
  FlexFit fit = FlexFit.loose,
  required Widget child,
})
```

创建一个控制 [Row]、[Column] 或 [Flex] 中某个子组件如何伸缩的组件。

## 实例属性

### fit

一个可伸缩子组件如何内接到可用空间中。

如果 [flex] 非零，[fit] 决定该子组件是否填满父组件在布局期间提供的空间。如果 fit 为 [FlexFit.tight]，则要求子组件必须填满可用空间。如果 fit 为 [FlexFit.loose]，则子组件最多可以达到可用空间那么大（但也可以更小）。

### flex

用于该子组件的 flex 因子。

如果为零，则该子组件不可伸缩，由其自身决定大小。如果非零，则该子组件在主轴上可占据的空间量，由（在放置完不可伸缩的子组件后）按各可伸缩子组件的 flex 因子分配剩余空间来确定。
