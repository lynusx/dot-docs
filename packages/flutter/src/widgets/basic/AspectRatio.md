---
title: AspectRatio
slug: AspectRatio-class
---

一个试图将子组件调整为特定宽高比的组件。

宽高比以宽度与高度的比值表示。例如，16:9 的宽:高宽高比对应的值为 16.0/9.0。

{@youtube 560 315 https://www.youtube.com/watch?v=XcnP3_mO_Ms}

[AspectRatio] 组件使用一个有限的迭代过程来为子组件计算合适的约束，然后用这些约束对子组件进行一次布局。这个迭代过程是高效的，不需要多次布局。

该组件首先尝试布局约束允许的最大宽度，然后通过对该宽度应用给定的宽高比（以宽度与高度的比值表示）来确定组件的高度。

如果最大宽度是无限的，则改为通过对最大高度应用宽高比来确定初始宽度。

之后该组件会检查计算出的尺寸是否符合父组件的约束；如果不符合，就会在考虑这些约束的情况下重新计算尺寸。

如果该组件在检查了每一项约束之后仍未找到可行的尺寸，它最终会为子组件选择一个满足布局约束、但不满足宽高比约束的尺寸。

{@tool dartpad}
本示例展示了当父组件的宽度约束为无限时，[AspectRatio] 是如何设置宽度的。由于父组件允许的高度是一个固定值，实际宽度会通过给定的 [aspectRatio] 来确定。

在这个示例中，高度固定为 100.0，宽高比设为 16 / 9，因此宽度为 100.0 / 9 * 16。

** See code in examples/api/lib/widgets/basic/aspect_ratio.0.dart **
{@end-tool}

{@tool dartpad}
第二个示例使用了 2.0 的宽高比，其布局约束要求宽度在 0.0 到 100.0 之间，高度在 0.0 到 100.0 之间。该组件会选择 100.0 的宽度（允许的最大值）和 50.0 的高度（以匹配宽高比）。

** See code in examples/api/lib/widgets/basic/aspect_ratio.1.dart **
{@end-tool}

{@tool dartpad}
第三个示例与第二个类似，但宽高比设为 0.5。该组件仍然选择 100.0 的宽度（允许的最大值），并尝试使用 200.0 的高度。遗憾的是，这违反了约束，因为子组件的高度最多只能是 100.0 像素。于是该组件会取这个高度值，再次应用宽高比，得到 50.0 的宽度。这个宽度满足约束条件，因此子组件最终获得 50.0 的宽度和 100.0 的高度。如果这个宽度也不被允许，该组件会继续在约束条件中进行迭代。

** See code in examples/api/lib/widgets/basic/aspect_ratio.2.dart **
{@end-tool}

## 在无约束情况下设置宽高比

在使用像 [FittedBox] 这样的组件时，约束是无界的。这会导致 [AspectRatio] 无法找到一组合适的约束来应用。在这种情况下，可以考虑改用 [SizedBox] 显式设置尺寸，而不是用 [AspectRatio] 设置宽高比。之后这个尺寸会被 [FittedBox] 适当地缩放。

另请参阅：

- [Align]，一个在自身范围内对齐其子组件、并可选择根据子组件大小调整自身大小的组件。
- [ConstrainedBox]，一个为其子组件施加额外约束的组件。
- [UnconstrainedBox]，一个尝试让其子组件在不受约束的情况下绘制的容器。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const AspectRatio({Key? key, required double aspectRatio, Widget? child})
```

创建一个具有特定宽高比的组件。

[aspectRatio] 参数必须是大于零的有限数。

## 实例属性

### aspectRatio

试图使用的宽高比。

宽高比以宽度与高度的比值表示。例如，16:9 的宽:高宽高比对应的值为 16.0/9.0。
