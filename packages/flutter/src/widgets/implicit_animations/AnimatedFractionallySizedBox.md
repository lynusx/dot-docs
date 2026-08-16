---
title: AnimatedFractionallySizedBox
slug: AnimatedFractionallySizedBox-class
---

[FractionallySizedBox] 的动画版本，只要给定的 [widthFactor] 或 [heightFactor] 发生变化，就会在给定的时长内自动过渡子组件的大小；只要给定的 [alignment] 发生变化，也会自动过渡子组件的位置。

对于动画效果，你可以选择一个 [curve] 以及一个 [duration]，组件会自动动画过渡到新的目标 [widthFactor] 或 [heightFactor]。

{@tool dartpad}
以下示例在两种状态之间过渡一个 [AnimatedFractionallySizedBox]。点按时会使用 [Curves.fastOutSlowIn] 作为 [curve]，调整 [heightFactor]、[widthFactor] 以及 [alignment] 属性。

** See code in examples/api/lib/widgets/implicit_animations/animated_fractionally_sized_box.0.dart **
{@end-tool}

另请参阅：

- [AnimatedAlign]，是 [Align] 的隐式动画版本。
- [AnimatedContainer]，可以一次过渡更多的值。
- [AnimatedSlide]，可以按相对于子组件自身大小的给定偏移量动画过渡其位移。
- [AnimatedPositioned]，作为 [Stack] 的子组件时，只要给定的位置发生变化，就会在给定的时长内自动过渡其子组件的位置。

## 构造函数

### new

```dart
const AnimatedFractionallySizedBox({
  Key? key,
  AlignmentGeometry alignment = Alignment.center,
  Widget? child,
  double? heightFactor,
  double? widthFactor,
  Curve curve,
  required Duration duration,
  VoidCallback? onEnd,
})
```

创建一个以隐式方式将子组件的大小调整为总可用空间的一个比例、并以隐式方式通过对齐方式定位子组件的组件。

如果非空，[widthFactor] 和 [heightFactor] 参数必须是非负数。

## 实例属性

### alignment

{@macro flutter.widgets.basic.fractionallySizedBox.alignment}

### child

树中此组件下方的组件。

{@macro flutter.widgets.ProxyWidget.child}

### heightFactor

{@macro flutter.widgets.basic.fractionallySizedBox.heightFactor}

### widthFactor

{@macro flutter.widgets.basic.fractionallySizedBox.widthFactor}
