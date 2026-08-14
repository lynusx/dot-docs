---
title: animation
slug: animation-library
---

Flutter 动画系统。

使用前，请导入 `package:flutter/animation.dart`。

本库提供了在 Flutter 中实现动画的基础构建模块。框架的其他层使用这些构建模块，为应用程序提供高级动画支持。例如，组件库中包含 [ImplicitlyAnimatedWidget] 和 [AnimatedWidget]，可以轻松为 [Widget] 的某些属性添加动画。如果这些动画组件无法满足特定场景的需求，则可以使用本库提供的基础构建模块来实现自定义动画效果。

本库仅依赖 Dart 核心库和 `physics.dart` 库。

### 基础：动画（Animation）类

Flutter 将动画表示为一个随给定时长变化的值，该值可以是任意类型。例如，它可以是一个 [double]，表示 [Widget] 淡出过程中的当前不透明度；也可以是某个组件的当前背景 [Color]，随着动画在两种颜色之间平滑过渡而变化。动画的当前值由一个 [Animation] 对象表示，[Animation] 是本动画库的核心类。除了当前动画值之外，[Animation] 对象还存储了当前的 [AnimationStatus]。该状态表示动画当前在概念上是从起点向终点运行，还是反方向运行；也可能表示动画当前停止在起点或终点。

其他对象可以在 [Animation] 上注册监听器，以便在动画值和/或动画状态发生变化时收到通知。[Widget] 可以通过 [Animation.addListener] 注册这样的 _值_ 监听器，从而在动画值发生变化时使用当前动画值重建自身。例如，某个组件可能会监听一个动画，每当动画值变化时就将其不透明度更新为该值。类似地，通过 [Animation.addStatusListener] 注册 _状态_ 监听器也很有用，可以在当前动画结束时触发其他操作。

举例来说，下面的视频展示了某组件不透明度动画在运行过程中，动画状态与动画值随时间发生的变化。此 [Animation] 由一个 [AnimationController] 驱动（详见下一节）。动画触发之前，动画状态为“dismissed”，值为 0.0。当值从 0.0 变为 1.0 使组件淡入时，状态变为“forward”。当组件在动画值为 1.0 时完全淡入后，状态变为“completed”。当动画再次触发使组件淡出时，动画状态变为“reverse”，动画值也随之变回 0.0。此时组件完全淡出，动画状态又变回“dismissed”，直到动画再次被触发。

{@animation 420 100 https://flutter.github.io/assets-for-api-docs/assets/animation/animation_status_value.mp4}

虽然无法直接实例化 [Animation]（它是一个抽象类），但可以使用 [AnimationController] 来创建一个。

### 驱动动画：动画控制器（AnimationController）

[AnimationController] 是一种特殊的 [Animation]，每当运行应用程序的设备准备好显示新的一帧时，它就会推进自己的动画值（通常这个频率约为每秒 60 次）。凡是需要 [Animation] 的地方，都可以使用 [AnimationController]。顾名思义，[AnimationController] 还提供了对其 [Animation] 的控制：它实现了在任意时刻停止动画、以及正向或反向运行动画的方法。

默认情况下，[AnimationController] 在正向运行时，会在给定时长内将其动画值从 0.0 线性增加到 1.0。在许多场景下，你可能希望动画值使用不同的类型、改变动画值的取值范围，或者改变动画在各个值之间变化的方式。这可以通过包装该动画来实现：将其包装在一个 [Animatable]（见下文）中，可以将动画值的范围改为不同的范围或类型（例如为 [Color] 或 [Rect] 添加动画）。此外，还可以将动画包装在 [CurvedAnimation] 中，为其应用一条 [Curve]。这样，动画值就不再是线性增加，而是按照给定的曲线变化。框架内置了许多曲线（见 [Curves]）。例如，[Curves.easeOutCubic] 会在动画开始阶段快速增加动画值，然后逐渐减速，直至到达目标值：

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_cubic.mp4}

### 为不同类型添加动画：Animatable

`Animatable<T>` 是一种对象，它接收一个 `Animation<double>` 作为输入，并生成一个 `T` 类型的值。这类对象可以用来将 [AnimationController]（或任何其他 [double] 类型的 [Animation]）的动画值范围转换为不同的范围。这个新的范围甚至不必再是 double 类型。借助 [Animatable]（例如 [Tween] 或 [TweenSequence]，见下文），可以使用 [AnimationController] 在给定时长内，将 [Color]、[Rect]、[Size] 等多种类型的值从一个平滑过渡到另一个。

### 插值计算：补间动画（Tween）

[Tween] 应用于 [double] 类型的 [Animation]，用来改变动画值的范围和类型。例如，要让某个 [Widget] 的背景在两种 [Color] 之间平滑过渡，可以使用 [ColorTween]。每个 [Tween] 都指定一个起始值和一个结束值。随着驱动该 [Tween] 的 [Animation] 的动画值从 0.0 变化到 1.0，[Tween] 会在起始值和结束值之间产生插值结果。当驱动该 [Tween] 的 [Animation] 的动画值趋近于 1.0 时，[Tween] 产生的值通常也会越来越接近其结束值。

下面的视频展示了当动画值从 0.0 变化到 1.0 再变回 0.0 时，[IntTween]、`Tween<double>` 和 [ColorTween] 产生的示例值：

{@animation 530 150 https://flutter.github.io/assets-for-api-docs/assets/animation/tweens.mp4}

一个 [Animation] 或 [AnimationController] 可以驱动多个 [Tween]。例如，要并行为某组件的大小和颜色添加动画，可以创建一个 [AnimationController]，用它驱动一个 [SizeTween] 和一个 [ColorTween]。

框架内置了许多 [Tween] 子类（如 [IntTween]、[SizeTween]、[RectTween] 等），用于为常见属性添加动画。

### 交错动画：TweenSequence

[TweenSequence] 可以帮助你分阶段平滑地为给定属性添加动画。序列中的每个 [Tween] 负责不同的阶段，并具有一个关联的权重。动画运行时，各个阶段依次执行。举例来说，假设你想让某组件的背景先从黄色变为绿色，短暂停顿后再变为红色。为此，可以在一个补间动画序列中指定三个补间动画：一个从黄色变为绿色的 [ColorTween]，一个只是保持绿色不变的 [ConstantTween]，以及另一个从绿色变为红色的 [ColorTween]。对于每个补间动画，你都需要为其指定一个权重，用来表示该补间动画相对于其他所有补间动画所占用的时间比例。如果我们给两个 [ColorTween] 都指定权重 2，给 [ConstantTween] 指定权重 1，那么 [ColorTween] 所描述的过渡阶段所花费的时间，就是 [ConstantTween] 阶段的两倍。和普通的 [Tween] 一样，[TweenSequence] 也由一个 [Animation] 驱动：当驱动它的 [Animation] 从 0.0 运行到 1.0 时，[TweenSequence] 会依次经历它的所有阶段。

下面的视频展示了上一段中描述的动画：

{@animation 646 250 https://flutter.github.io/assets-for-api-docs/assets/animation/tween_sequence.mp4}

另请参阅：

- flutter.dev 上的[动画简介](https://docs.flutter.dev/ui/animations)。
- flutter.dev 上的[动画教程](https://docs.flutter.dev/ui/animations/tutorial)。
- [示例应用](https://github.com/flutter/samples/tree/main/animations)，展示了 Flutter 的动画功能。
- [ImplicitlyAnimatedWidget] 及其子类，这些是能够隐式为属性变化添加动画的 [Widget]。
- [AnimatedWidget] 及其子类，这些是接收显式 [Animation] 来为属性添加动画的 [Widget]。
  </content>
