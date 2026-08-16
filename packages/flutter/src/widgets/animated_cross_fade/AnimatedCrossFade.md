---
title: AnimatedCrossFade
slug: AnimatedCrossFade-class
---

在两个给定子级之间进行交叉淡入淡出，并在两者尺寸之间自身也做动画过渡的组件。

{@youtube 560 315 https://www.youtube.com/watch?v=PGK2UUAyE54}

该动画通过 [crossFadeState] 参数控制。[firstCurve] 和 [secondCurve] 分别表示两个子级的不透明度曲线。[firstCurve] 是反向的，也就是说，若传入一条递增曲线（如 [Curves.linear]），它表现为淡出。[sizeCurve] 是在淡出子级尺寸与淡入子级尺寸之间做动画时所使用的曲线。

该组件用于让宽度相同的一对组件互相淡入淡出。如果两个子级高度不同，动画期间会通过对齐它们的顶边来裁剪溢出的子级，这意味着底部会被裁掉。

当一个已存在的 [AnimatedCrossFade] 在重建时其 [crossFadeState] 属性的值发生变化，动画会自动触发。

{@tool snippet}

以下代码在两种 Flutter 徽标的表现形式之间做淡入淡出。它依赖一个布尔字段 `_first`：当 `_first` 为 true 时显示第一个徽标，否则显示第二个徽标。该字段状态改变时，[AnimatedCrossFade] 组件会在三秒内让两种徽标形式相互交叉淡入淡出。

```dart
AnimatedCrossFade(
  duration: const Duration(seconds: 3),
  firstChild: const FlutterLogo(style: FlutterLogoStyle.horizontal, size: 100.0),
  secondChild: const FlutterLogo(style: FlutterLogoStyle.stacked, size: 100.0),
  crossFadeState: _first ? CrossFadeState.showFirst : CrossFadeState.showSecond,
)
```

{@end-tool}

另请参阅：

- [AnimatedOpacity]，在“无内容”与单个子级之间做淡入淡出。
- [AnimatedSwitcher]，通过可自定义的过渡效果将一个子级替换为新的子级，支持同时进行多个交叉淡入淡出。
- [AnimatedSize]，[AnimatedCrossFade] 用于自动改变尺寸所依赖的更底层组件。

## 构造函数

### new

```dart
const AnimatedCrossFade({
  Key? key,
  required Widget firstChild,
  required Widget secondChild,
  Curve firstCurve = Curves.linear,
  Curve secondCurve = Curves.linear,
  Curve sizeCurve = Curves.linear,
  AlignmentGeometry alignment = Alignment.topCenter,
  required CrossFadeState crossFadeState,
  required Duration duration,
  Duration? reverseDuration,
  AnimatedCrossFadeBuilder layoutBuilder = defaultLayoutBuilder,
  bool excludeBottomFocus = true,
  Clip clipBehavior = Clip.hardEdge,
  VoidCallback? onEnd,
})
```

创建一个交叉淡入淡出动画组件。

动画的 [duration] 对所有组成部分（淡入、淡出以及尺寸变化）都是相同的；你可以传入 [Interval] 而非 [Curve] 以获得更精细的控制，例如在两个淡入淡出之间制造重叠。

## 静态方法

### defaultLayoutBuilder

```dart
Widget defaultLayoutBuilder(
  Widget topChild,
  Key topChildKey,
  Widget bottomChild,
  Key bottomChildKey,
)
```

[AnimatedCrossFade] 使用的默认布局算法。

顶层子级会被放入一个大小与自身匹配的 [Stack] 中。底层子级会被定位在同一个 stack 的顶部，其宽度会适配，但不会强制其高度。随后该 stack 会被裁剪。

这是 [layoutBuilder] 的默认值，实现了 [AnimatedCrossFadeBuilder]。

## 实例属性

### alignment

在尺寸变化的动画过程中，子级应如何对齐。

默认值为 [Alignment.topCenter]。

另请参阅：

- [Alignment]，一个包含便捷常量、通常用于指定 [AlignmentGeometry] 的类。
- [AlignmentDirectional]，与 [Alignment] 类似，用于指定相对于文本方向的对齐方式。

### clipBehavior

控制在交叉淡入淡出过渡期间内容是否被裁剪。

在 [firstChild] 与 [secondChild] 之间进行尺寸过渡时，默认会裁剪内容，以防止其溢出动画组件的边界框。

将其设为 [Clip.none] 可完全禁用裁剪。这对带有阴影或延伸至边界之外的视觉效果的组件很有用。

默认值为 [Clip.hardEdge]。

### crossFadeState

动画完成后将显示的子级。

### duration

整个编排动画的持续时间。

### excludeBottomFocus

若为 true，则等效于在底层组件处于交叉淡入淡出堆栈底部期间，用 [ExcludeFocus] 组件将其包裹。

默认值为 true。若为 false，堆栈中底层的组件可以保持获得焦点，直到顶层组件请求焦点为止。这在不同 [TextField] 之间做动画切换时很有用，可使键盘在交叉淡入淡出动画期间保持打开状态。

### firstChild

当 [crossFadeState] 为 [CrossFadeState.showFirst] 时可见的子级。在 [crossFadeState] 从 [CrossFadeState.showFirst] 过渡到 [CrossFadeState.showSecond]（或反向过渡）时，它会淡出。

### firstCurve

第一个子级的淡入淡出曲线。

默认值为 [Curves.linear]。

### layoutBuilder

用于定位 [firstChild] 和 [secondChild] 组件的构建器。

该方法返回的组件会被包裹在一个 [AnimatedSize] 中。

默认情况下会使用 [AnimatedCrossFade.defaultLayoutBuilder]，它使用一个 [Stack]，将 `bottomChild` 对齐到堆栈顶部，同时把 `topChild` 作为未定位的子级来填充给定的约束。当 [AnimatedCrossFade] 处于可以改变尺寸的位置、且子级本身不具有伸缩性时，这种方式效果良好。但是，如果子级对自身尺寸不那么在意（例如放在 [Center] 里的 [CircularProgressIndicator]），或者 [AnimatedCrossFade] 被强制为某个特定尺寸，那么在交叉淡入淡出状态改变时，组件可能会出现跳动。

### onEnd

每次动画完成时调用。

这对于在当前动画结束时触发额外操作（例如另一个动画）很有用。

### reverseDuration

反向运行时，整个编排动画的持续时间。

如果未提供，默认使用 [duration]。

### secondChild

当 [crossFadeState] 为 [CrossFadeState.showSecond] 时可见的子级。在 [crossFadeState] 从 [CrossFadeState.showFirst] 过渡到 [CrossFadeState.showSecond]（或反向过渡）时，它会淡入。

### secondCurve

第二个子级的淡入淡出曲线。

默认值为 [Curves.linear]。

### sizeCurve

在两个子级尺寸之间做动画的曲线。

默认值为 [Curves.linear]。
