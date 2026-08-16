---
title: AnimatedContainer
slug: AnimatedContainer-class
---

[Container] 的动画版本，会在一段时间内逐渐改变自身的值。

当属性发生变化时，[AnimatedContainer] 会根据提供的 curve 和 duration，在属性的新旧值之间自动执行动画。为 null 的属性不会执行动画。它的子组件及后代组件不会执行动画。

这个类适合用内部的 [AnimationController] 在 [Container] 的不同参数之间生成简单的隐式过渡效果。对于更复杂的动画，你可能需要使用 [AnimatedWidget] 的子类，例如 [DecoratedBoxTransition]，或者使用自己的 [AnimationController]。

{@youtube 560 315 https://www.youtube.com/watch?v=yI-8QHpGIP4}

{@tool dartpad}
以下示例（如上图所示）在两种状态之间过渡一个 AnimatedContainer。点按时会调整 `height`、`width`、`color` 以及 [alignment] 属性。

** See code in examples/api/lib/widgets/implicit_animations/animated_container.0.dart **
{@end-tool}

另请参阅：

- [AnimatedPadding]，是此组件的一个子集，只支持动画过渡 [padding]。
- [布局组件目录](https://flutter.dev/widgets/layout/)。
- [AnimatedPositioned]，作为 [Stack] 的子组件时，只要给定的位置发生变化，就会在给定的时长内自动过渡其子组件的位置。
- [AnimatedAlign]，只要给定的 [AnimatedAlign.alignment] 发生变化，就会在给定的时长内自动过渡其子组件的位置。
- [AnimatedSwitcher]，通过可自定义的过渡效果将一个子组件替换为新的子组件。
- [AnimatedCrossFade]，在两个子组件之间执行淡入淡出效果，并对它们的大小进行插值过渡。

## 构造函数

### new

```dart
AnimatedContainer({
  Key? key,
  AlignmentGeometry? alignment,
  EdgeInsetsGeometry? padding,
  Color? color,
  Decoration? decoration,
  Decoration? foregroundDecoration,
  double? width,
  double? height,
  BoxConstraints? constraints,
  EdgeInsetsGeometry? margin,
  Matrix4? transform,
  AlignmentGeometry? transformAlignment,
  Widget? child,
  Clip clipBehavior = Clip.none,
  Curve curve,
  required Duration duration,
  VoidCallback? onEnd,
})
```

创建一个以隐式方式对其参数执行动画的容器。

## 实例属性

### alignment

在容器内对齐 [child]。

如果非空，容器会扩展以填满其父组件，并根据给定的值在自身内部定位子组件。如果传入的约束是无边界的，那么子组件会改为按其自身大小收缩包裹。

如果 [child] 为 null，则此属性会被忽略。

另请参阅：

- [Alignment]，一个带有便捷常量的类，通常用于指定 [AlignmentGeometry]。
- [AlignmentDirectional]，类似 [Alignment]，用于指定相对于文本方向的对齐方式。

### child

容器所包含的 [child]。

如果为 null，并且 [constraints] 是无边界的或同样为 null，容器会扩展以填满其父组件中所有可用空间，除非父组件提供无边界约束，在这种情况下容器会尝试尽可能小。

{@macro flutter.widgets.ProxyWidget.child}

### clipBehavior

当 [AnimatedContainer.decoration] 非空时的裁剪行为。

默认为 [Clip.none]。如果 [decoration] 为 null，则此属性必须为 [Clip.none]。

与 [AnimatedContainer] 的其他属性不同，此属性的变化会立即生效，不会执行动画。

如果要应用裁剪，所提供 decoration 的 [Decoration.getClipPath] 方法必须返回一条裁剪路径。（并非所有 decoration 都支持这一点；该方法的默认实现会抛出 [UnsupportedError]。）

### constraints

应用于子组件的附加约束。

构造函数中的 `width` 和 `height` 参数会与 `constraints` 参数合并，共同设置此属性。

[padding] 位于约束的内侧。

### decoration

绘制在 [child] 后面的 decoration。

构造函数中提供了一种指定纯色的简写方式：设置 `color` 参数而不是 `decoration` 参数。

### foregroundDecoration

绘制在子组件前面的 decoration。

### margin

围绕 [decoration] 和 [child] 的空白区域。

### padding

嵌入在 [decoration] 内侧的空白区域。如果存在 [child]，会被放置在这块内边距之内。

### transform

在绘制容器之前应用的变换矩阵。

### transformAlignment

指定了 [transform] 时，相对于容器大小的原点对齐方式。

当 [transform] 为 null 时，此属性的值会被忽略。

另请参阅：

- [Transform.alignment]，此属性正是用来设置它的。
