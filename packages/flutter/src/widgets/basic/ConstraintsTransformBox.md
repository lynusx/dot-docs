---
title: ConstraintsTransformBox
slug: ConstraintsTransformBox-class
---

一个容器组件，会对其约束应用任意变换，并使用变换后得到的 [BoxConstraints] 来调整子组件的大小，可选择进行裁剪，或将溢出视为错误。

该容器通过对自身约束应用 [constraintsTransform] 所创建的 [BoxConstraints] 来调整子组件的大小。之后该容器会在自身约束的限制范围内，尝试采用与子组件相同的大小。如果最终得到的大小不同，则会根据 [alignment] 对齐子组件。如果容器无法扩展到足以容纳整个子组件，且 [clipBehavior] 不是 [Clip.none]，子组件就会被裁剪。

在调试模式下，如果 [clipBehavior] 为 [Clip.none] 且子组件超出容器范围，控制台会打印一条警告，并在发生溢出的位置出现黑黄相间的条纹区域。

当 [child] 为 null 时，该组件会尽可能小，且永远不会溢出。

该组件可用于确保 [child] 的某些自然尺寸得到遵循，否则可以在开发期间及早发出警告。例如，如果 [child] 需要一个最小高度才能完整显示其内容，可以将 [constraintsTransform] 设为 [maxHeightUnconstrained]，这样一来，如果父级 [RenderObject] 未能提供足够的垂直空间，调试模式下会显示警告，同时仍然允许 [child] 在垂直方向上增长：

{@tool snippet}

在以下代码片段中，[Card] 保证至少与其"自然"高度一样高。与 [UnconstrainedBox] 不同的是，如果其"自然"高度小于 40 像素，它会变得更高。如果 [Container] 的高度不足以显示 [Card] 的完整内容，调试模式下会给出警告。

```dart
Container(
  constraints: const BoxConstraints(minHeight: 40, maxHeight: 100),
  alignment: Alignment.center,
  child: const ConstraintsTransformBox(
    constraintsTransform: ConstraintsTransformBox.maxHeightUnconstrained,
    child: Card(child: Text('Hello World!')),
  )
)
```

{@end-tool}

另请参阅：

- [ConstrainedBox]，它渲染一个为其子组件施加约束的盒子。
- [OverflowBox]，一个为其子组件施加额外约束、并允许子组件溢出自身的组件。
- [UnconstrainedBox]，它允许其子组件在不受约束的情况下渲染自身，并扩展以适应子组件。

## 构造函数

### new

```dart
const ConstraintsTransformBox({
  Key? key,
  Widget? child,
  TextDirection? textDirection,
  AlignmentGeometry alignment = Alignment.center,
  required BoxConstraintsTransform constraintsTransform,
  Clip clipBehavior = Clip.none,
  String debugTransformType = '',
})
```

创建一个使用函数来变换传递给其子组件的约束的组件。如果子组件超出父组件的约束，调试模式下会给出警告。

`debugTransformType` 参数会为该组件添加一个调试标签。

`alignment`、`clipBehavior` 和 `constraintsTransform` 参数不能为 null。

## 静态方法

### heightUnconstrained

```dart
BoxConstraints heightUnconstrained(BoxConstraints constraints)
```

一个从输入中移除高度约束的 [BoxConstraintsTransform]。

将 [constraintsTransform] 设为该函数，可以让 [child] 以其"自然"高度渲染（相当于将 `constrainedAxis` 设为 [Axis.vertical] 的 [UnconstrainedBox]）。

### maxHeightUnconstrained

```dart
BoxConstraints maxHeightUnconstrained(BoxConstraints constraints)
```

一个从输入中移除 `maxHeight` 约束的 [BoxConstraintsTransform]。

将 [constraintsTransform] 设为该函数，可以让 [child] 以其"自然"高度或传入的 [BoxConstraints] 的 `minHeight` 中较大的一个进行渲染。

### maxUnconstrained

```dart
BoxConstraints maxUnconstrained(BoxConstraints constraints)
```

一个同时从输入中移除 `maxWidth` 和 `maxHeight` 约束的 [BoxConstraintsTransform]。

将 [constraintsTransform] 设为该函数，可以让 [child] 至少以其"自然"尺寸渲染，并且如果传入的 [BoxConstraints] 在某个轴上有更大的最小约束，还可以沿该轴增长。

### maxWidthUnconstrained

```dart
BoxConstraints maxWidthUnconstrained(BoxConstraints constraints)
```

一个从输入中移除 `maxWidth` 约束的 [BoxConstraintsTransform]。

将 [constraintsTransform] 设为该函数，可以让 [child] 以其"自然"宽度或传入的 [BoxConstraints] 的 `minWidth` 中较大的一个进行渲染。

### unconstrained

```dart
BoxConstraints unconstrained(BoxConstraints constraints)
```

一个始终返回不对任一维度施加约束的 [BoxConstraints]（即 `const BoxConstraints()`）的 [BoxConstraintsTransform]。

将 [constraintsTransform] 设为该函数，可以让 [child] 以其"自然"尺寸渲染（相当于将 `constrainedAxis` 设为 null 的 [UnconstrainedBox]）。

### unmodified

```dart
BoxConstraints unmodified(BoxConstraints constraints)
```

一个始终原样返回其参数的 [BoxConstraintsTransform]（即一个恒等函数）。

如果将 [constraintsTransform] 设为该函数，[ConstraintsTransformBox] 就会变成一个不影响布局的代理组件。

### widthUnconstrained

```dart
BoxConstraints widthUnconstrained(BoxConstraints constraints)
```

一个从输入中移除宽度约束的 [BoxConstraintsTransform]。

将 [constraintsTransform] 设为该函数，可以让 [child] 以其"自然"宽度渲染（相当于将 `constrainedAxis` 设为 [Axis.horizontal] 的 [UnconstrainedBox]）。

## 实例属性

### alignment

在布局子组件时使用的对齐方式（如果子组件的大小与该组件不同）。

如果这是一个 [AlignmentDirectional]，则 [textDirection] 不能为 null。

另请参阅：

- 关于不感知 [Directionality] 的对齐方式，请参阅 [Alignment]。
- 关于感知 [Directionality] 的对齐方式，请参阅 [AlignmentDirectional]。

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

{@template flutter.widgets.ConstraintsTransformBox.clipBehavior}
在调试模式下，如果 [clipBehavior] 为 [Clip.none]，且子组件超出其约束，控制台会打印一条警告，并在发生溢出的位置出现黑黄相间的条纹区域。对于 [clipBehavior] 的其他取值，内容会相应地被裁剪。
{@endtemplate}

默认为 [Clip.none]。

### constraintsTransform

{@template flutter.widgets.constraintsTransform}
用于变换传入的 [BoxConstraints]、以确定 [child] 大小的函数。

该函数必须返回一个满足 [BoxConstraints.isNormalized] 的 [BoxConstraints]。

关于预定义的常见 [BoxConstraintsTransform]，请参阅 [ConstraintsTransformBox]。
{@endtemplate}

### textDirection

当 [alignment] 是 [AlignmentDirectional] 时，用于解释该值的文本方向。

默认为 null，此时会使用 [Directionality.maybeOf] 来确定文本方向。
