---
title: RepeatingAnimationBuilder
slug: RepeatingAnimationBuilder-class
---

对某个 [Animatable] 值进行动画处理并无限重复的组件。

该动画持续循环，从 [Animatable] 在 0.0 处产生的值变化到 1.0 处的值。[builder] 接收该 [Animatable] 产生的当前值，并据此构建子组件。当动画到达 1.0 时，会根据配置的 [repeatMode]，要么从 0.0 重新开始，要么反向播放。当 [paused] 为 true 时，动画会停在当前值上。

{@tool dartpad}
本示例展示了一个可暂停和恢复的持续旋转方块。

** See code in examples/api/lib/widgets/repeating_animation_builder/repeating_animation_builder.0.dart **
{@end-tool}

对于更复杂、有状态或需要协调的动画，可以考虑直接管理一个 [AnimationController]，并将其与 [AnimatedBuilder] 或 [AnimatedWidget] 组合使用。

另请参阅：

- [TweenAnimationBuilder]：对某个 tween 值播放一次动画。
- [AnimationController.repeat]：本组件底层所依赖的机制。

## 构造函数

### new

```dart
const RepeatingAnimationBuilder({
  Key? key,
  required Animatable<T> animatable,
  required Duration duration,
  Curve curve = Curves.linear,
  RepeatMode repeatMode = RepeatMode.restart,
  bool paused = false,
  required ValueWidgetBuilder<T> builder,
  Widget? child,
})
```

创建一个重复播放动画的组件。

## 实例属性

### animatable

要反复驱动的 animatable。

通常是 [Tween] 或 [TweenSequence]，但也接受任何能产生 [T] 类型值的 [Animatable]。

### builder

用于创建带动画效果的组件子树的构建器。

每当动画值发生变化时都会调用该构建器。如果子树的某一部分不依赖动画，可以用可选的 child 来避免不必要的重建。

### child

传给构建器的可选组件。

如果某个构建器回调的返回值中包含不依赖动画的子树，一次性构建该子树、而不是在每个动画帧都重建它，效率会更高。

如果将预先构建好的子树作为 child 参数传入，[RepeatingAnimationBuilder] 会把它传回 [builder] 函数，以便将其纳入构建结果。

使用这种预构建的 child 完全是可选的，但在某些情况下可以显著提升性能，因此是一种良好实践。

### curve

在动画输入被传给 [animatable] 之前所应用的曲线。

换句话说，该曲线会对控制器 0.0 到 1.0 的时间线进行变换，变换后的值再被送入 [animatable]。

默认为 [Curves.linear]。

### duration

动画的持续时间。

如果 [repeatMode] 为 [RepeatMode.restart]，此值就是从 0.0 到 1.0 整个动画序列的持续时间。

如果 [repeatMode] 为 [RepeatMode.reverse]，正向段（0.0 到 1.0）和反向段（1.0 到 0.0）各自都会持续这段时间。完整的一次正向加反向循环所需的总时间是此值的两倍。

### paused

动画当前是否处于暂停状态。

为 true 时，动画会停在当前值上。改为 false 时，动画会从该值继续播放。默认为 false。

### repeatMode

动画到达 1.0 之后的行为方式。

设为 [RepeatMode.reverse] 时，动画会先正向播放再反向播放。默认为 [RepeatMode.restart]，即跳回 0.0 并从那里继续播放。
