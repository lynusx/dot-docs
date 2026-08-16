---
title: AnimatedAlign
slug: AnimatedAlign-class
---

[Align] 的动画版本，只要给定的 [alignment] 发生变化，就会在给定的时长内自动过渡子组件的位置。

下面是效果示意，使用了 [Curves.fastOutSlowIn] 作为 [curve]。
{@animation 250 266 https://flutter.github.io/assets-for-api-docs/assets/widgets/animated_align.mp4}

对于动画效果，你可以选择一个 [curve] 以及一个 [duration]，组件会自动动画过渡到新的目标 [alignment]。如果你需要对动画有更多控制（例如想在动画中途停止它），可以考虑改用 [AlignTransition]，它接受一个提供好的 [Animation] 作为参数。虽然这样可以精细调整动画，但也需要更多的开发成本，因为你必须手动管理底层 [AnimationController] 的生命周期。

{@tool dartpad}
以下代码实现了 [AnimatedAlign] 组件，使用了 [Curves.fastOutSlowIn] 作为 [curve]。

** See code in examples/api/lib/widgets/implicit_animations/animated_align.0.dart **
{@end-tool}

另请参阅：

- [AnimatedContainer]，可以一次过渡更多的值。
- [AnimatedPadding]，可以动画过渡内边距而非对齐方式。
- [AnimatedSlide]，可以按相对于子组件自身大小的给定偏移量动画过渡其位移。
- [AnimatedPositioned]，作为 [Stack] 的子组件时，只要给定的位置发生变化，就会在给定的时长内自动过渡其子组件的位置。

## 构造函数

### new

```dart
const AnimatedAlign({
  Key? key,
  required AlignmentGeometry alignment,
  Widget? child,
  double? heightFactor,
  double? widthFactor,
  Curve curve,
  required Duration duration,
  VoidCallback? onEnd,
})
```

创建一个通过隐式动画的对齐方式来定位子组件的组件。

## 实例属性

### alignment

如何对齐子组件。

[Alignment] 的 x 和 y 值分别控制水平和垂直对齐方式。x 值为 -1.0 表示子组件的左边缘与父组件的左边缘对齐，而 x 值为 1.0 表示子组件的右边缘与父组件的右边缘对齐。其他值按线性方式插值（或外推）。例如，值为 0.0 表示子组件的中心与父组件的中心对齐。

另请参阅：

- [Alignment]，其中有更多细节，以及一些用于常见位置的便捷常量。
- [AlignmentDirectional]，其水平坐标方向取决于 [TextDirection]。

### child

树中此组件下方的组件。

{@macro flutter.widgets.ProxyWidget.child}

### heightFactor

如果非空，则将其高度设为子组件高度乘以该系数的结果。

必须大于或等于 0.0，默认为 null。

### widthFactor

如果非空，则将其宽度设为子组件宽度乘以该系数的结果。

必须大于或等于 0.0，默认为 null。
