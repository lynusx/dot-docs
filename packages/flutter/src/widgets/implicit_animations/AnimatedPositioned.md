---
title: AnimatedPositioned
slug: AnimatedPositioned-class
---

[Positioned] 的动画版本，只要给定的位置发生变化，就会在给定的时长内自动过渡子组件的位置。

{@youtube 560 315 https://www.youtube.com/watch?v=hC3s2YdtWt8}

只有作为 [Stack] 的子组件时才有效。

如果这个动画最终会改变子组件的 _尺寸_，那么这个组件是个不错的选择。如果希望尺寸保持不变、只是 _位置_ 随时间变化，那么可以考虑改用 [SlideTransition]。[SlideTransition] 在动画的每一帧只会触发重绘，而 [AnimatedPositioned] 还会触发重新布局。

下面是使用此组件效果的示意，使用了 [Curves.fastOutSlowIn] 作为 [curve]。
{@animation 250 266 https://flutter.github.io/assets-for-api-docs/assets/widgets/animated_positioned.mp4}

对于动画效果，你可以选择一个 [curve] 以及一个 [duration]，组件会自动动画过渡到新的目标位置。如果你需要对动画有更多控制（例如想在动画中途停止它），可以考虑改用 [PositionedTransition]，它接受一个提供好的 [Animation] 作为参数。虽然这样可以精细调整动画，但也需要更多的开发成本，因为你必须手动管理底层 [AnimationController] 的生命周期。

{@tool dartpad}
以下示例在两种状态之间过渡一个 AnimatedPositioned。点按时会调整 `height`、`width` 以及 [Positioned] 属性。

** See code in examples/api/lib/widgets/implicit_animations/animated_positioned.0.dart **
{@end-tool}

另请参阅：

- [AnimatedPositionedDirectional]，会适应当前环境中的 [Directionality]（与此组件相同，只不过是用于动画过渡 [PositionedDirectional]）。

## 构造函数

### new

```dart
const AnimatedPositioned({
  Key? key,
  required Widget child,
  double? left,
  double? top,
  double? right,
  double? bottom,
  double? width,
  double? height,
  Curve curve,
  required Duration duration,
  VoidCallback? onEnd,
})
```

创建一个以隐式方式对其位置执行动画的组件。

三个水平值（[left]、[right]、[width]）中只能设置两个，三个垂直值（[top]、[bottom]、[height]）中也只能设置两个。在这两种情况下，三个值中都必须至少有一个为 null。

### fromRect

```dart
AnimatedPositioned.fromRect({
  Key? key,
  required Widget child,
  required Rect rect,
  Curve curve,
  required Duration duration,
  VoidCallback? onEnd,
})
```

创建一个以隐式方式对其所占据矩形区域执行动画的组件。

## 实例属性

### bottom

子组件底边与 stack 底部之间的偏移量。

### child

树中此组件下方的组件。

{@macro flutter.widgets.ProxyWidget.child}

### height

子组件的高度。

三个垂直值（[top]、[bottom]、[height]）中只能设置两个。第三个必须为 null。

### left

子组件左边与 stack 左侧之间的偏移量。

### right

子组件右边与 stack 右侧之间的偏移量。

### top

子组件顶边与 stack 顶部之间的偏移量。

### width

子组件的宽度。

三个水平值（[left]、[right]、[width]）中只能设置两个。第三个必须为 null。
