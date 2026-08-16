---
title: AnimatedSwitcher
slug: AnimatedSwitcher-class
---

默认情况下，在新组件与此前设置为 [AnimatedSwitcher] 子级的组件之间进行交叉淡入淡出的组件。

{@youtube 560 315 https://www.youtube.com/watch?v=2W7POjFb88g}

如果切换足够快（即在 [duration] 结束之前），可以同时存在多个正在淡出的旧子级，而最新的子级则正在淡入。

如果“新”子级与“旧”子级的组件类型和 key 相同，只是参数不同，那么 [AnimatedSwitcher] *不会*在它们之间进行过渡，因为从框架的角度看它们是同一个组件，现有组件可以直接用新参数更新。要强制发生过渡，请为每个希望被视为唯一的子级组件设置 [Key]（通常是基于能区分该子级与其他子级的数据设置的 [ValueKey]）。

新子级可以复用某个已经在淡出的子级所用过的相同 key；两者不会因此被视为相关。（例如，若依次快速显示 key 为 A 的进度指示器、key 为 B 的图片，再次显示 key 为 A 的进度指示器，那么旧的进度指示器与图片会同时淡出，而新的进度指示器则会淡入。）

通过设置 [transitionBuilder]，可以将过渡类型从交叉淡入淡出改为自定义过渡效果。

{@tool dartpad}
本示例展示了一个计数器，每当数值变化时都会对文本组件的缩放做动画。

** See code in examples/api/lib/widgets/animated_switcher/animated_switcher.0.dart **
{@end-tool}

另请参阅：

- [AnimatedCrossFade]，仅在两个子级之间做淡入淡出，但同时会对它们的尺寸做插值处理，且可逆。
- [AnimatedOpacity]，可用于通过淡入淡出的方式在“无内容”与给定子级之间切换。
- [FadeTransition]，[AnimatedSwitcher] 用它来执行过渡效果。

## 构造函数

### new

```dart
const AnimatedSwitcher({
  Key? key,
  Widget? child,
  required Duration duration,
  Duration? reverseDuration,
  Curve switchInCurve = Curves.linear,
  Curve switchOutCurve = Curves.linear,
  AnimatedSwitcherTransitionBuilder transitionBuilder =
      AnimatedSwitcher.defaultTransitionBuilder,
  AnimatedSwitcherLayoutBuilder layoutBuilder =
      AnimatedSwitcher.defaultLayoutBuilder,
})
```

创建一个 [AnimatedSwitcher]。

## 静态方法

### defaultLayoutBuilder

```dart
Widget defaultLayoutBuilder(
  Widget? currentChild,
  List<Widget> previousChildren,
)
```

作为 [layoutBuilder] 默认值使用的布局构建器。

新子级会被放入一个 [Stack] 中，其尺寸会调整为与该子级或某个旧子级中较大者匹配。各子级会相互居中对齐。

这是一个 [AnimatedSwitcherLayoutBuilder] 函数。

### defaultTransitionBuilder

```dart
Widget defaultTransitionBuilder(
  Widget child,
  Animation<double> animation,
)
```

作为 [transitionBuilder] 默认值使用的过渡构建器。

新子级会被赋予一个 [FadeTransition]，当动画从 0.0 变化到 1.0 时不透明度增加，动画反向进行时不透明度减少。

这是一个 [AnimatedSwitcherTransitionBuilder] 函数。

## 实例属性

### child

当前要显示的子级组件。如果存在旧子级，那么在 [duration] 时间内，该旧子级会使用 [switchOutCurve] 淡出，同时新子级使用 [switchInCurve] 淡入。

如果不存在旧子级，则该子级会在 [duration] 时间内使用 [switchInCurve] 淡入。

若某个子级的类型或 [Key] 不同（参见 [Widget.canUpdate]），就会被视为“新”子级。

要更改所用的过渡类型，参见 [transitionBuilder]。

### duration

从旧的 [child] 值过渡到新值所需的时长。

当 [child] 属性被设为新子级时，会应用该时长。除非设置了 [reverseDuration]，否则淡出时也使用相同的时长。更改 [duration] 不会影响已在进行中的过渡的时长。

### layoutBuilder

一个函数，用一个组件把所有正在淡出的子级以及正在淡入的 [child] 包裹起来，负责将它们全部布局。该函数会在每次构建该组件时被调用，且不得返回 null。

默认值为 [AnimatedSwitcher.defaultLayoutBuilder]。

另请参阅：

- [AnimatedSwitcherLayoutBuilder]，了解布局构建器应如何工作的更多信息。

### reverseDuration

从新的 [child] 值过渡回旧值所需的时长。

当 [child] 属性被设为新子级时，会应用该时长。更改 [reverseDuration] 不会影响已在进行中的过渡的时长。

如果未设置，默认使用 [duration] 的值。

### switchInCurve

新 [child] 淡入过渡时所用的动画曲线。

当 [child] 属性被设为新子级时，会应用该曲线。更改 [switchInCurve] 不会影响已在进行中的过渡曲线。

淡出时使用 [switchOutCurve]；但如果在当前子级淡入过程中 [child] 发生变化，则会从该点开始反向运行 [switchInCurve]，而不是直接跳到 [switchOutCurve] 上的对应点。

### switchOutCurve

旧 [child] 淡出过渡时所用的动画曲线。

当子级淡入时（对第一个子级则是在组件创建时）会应用该曲线到 [child] 上。更改 [switchOutCurve] 不会影响已经可见组件的曲线，只会影响未来子级的曲线。

如果在当前子级淡入过程中 [child] 发生变化，则会从该点开始反向运行 [switchInCurve]，而不是直接跳到 [switchOutCurve] 上的对应点。

### transitionBuilder

一个函数，用一个动画包裹新的 [child]，当动画正向运行时该 [child] 淡入过渡，反向运行时淡出过渡。该函数只会在设置新的 [child] 时被调用（而非每次构建都调用），或者在设置新的 [transitionBuilder] 时被调用。如果设置了新的 [transitionBuilder]，则会用它为当前子级以及所有旧子级重新构建过渡效果。该函数不得返回 null。

默认值为 [AnimatedSwitcher.defaultTransitionBuilder]。

提供给该构建器的动画，会应用相应 [child] 首次提供时所给定的 [duration] 以及 [switchInCurve] 或 [switchOutCurve]。

另请参阅：

- [AnimatedSwitcherTransitionBuilder]，了解过渡构建器应如何工作的更多信息。
