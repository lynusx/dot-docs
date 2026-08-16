---
title: IntrinsicWidth
slug: IntrinsicWidth-class
---

一个将子组件调整为其最大固有宽度（intrinsic width）的组件。

举例来说，这个类在存在无限宽度可用、而你希望原本会试图无限扩展的子组件改为调整为更合理宽度时非常有用。此外，在 [IntrinsicWidth] 内部放置一个 [Column]，可以让该 [Column] 的所有子组件都达到最宽子组件的宽度。

该组件传递给其子组件的约束会遵循父组件的约束，因此如果约束不足以满足子组件的最大固有宽度，子组件获得的宽度就会比原本更小。同样，如果最小宽度约束大于子组件的最大固有宽度，子组件获得的宽度就会比原本更大。

如果 [stepWidth] 非 null，子组件的宽度会被吸附到 [stepWidth] 的倍数。类似地，如果 [stepHeight] 非 null，子组件的高度会被吸附到 [stepHeight] 的倍数。

这个类的开销相对较大，因为它会在最终布局阶段之前额外增加一次试探性的布局过程。请尽量避免使用它。在最坏情况下，该组件可能导致布局复杂度相对于树的深度达到 O(N²)。

另请参阅：

- [Align]，一个在自身范围内对齐其子组件的组件。它可用于放松传递给 [RenderIntrinsicWidth] 的约束，使 [RenderIntrinsicWidth] 的子组件可以比其父组件更小。
- [Row]，当与 [CrossAxisAlignment.stretch] 搭配使用时，可用于仅放松传递给 [RenderIntrinsicWidth] 的宽度约束，使 [RenderIntrinsicWidth] 子组件的宽度可以比其父组件更小。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const IntrinsicWidth({
  Key? key,
  double? stepWidth,
  double? stepHeight,
  Widget? child,
})
```

创建一个将子组件调整为其固有宽度的组件。

这个类的开销相对较大，请尽量避免使用它。

## 实例属性

### stepHeight

如果非 null，强制子组件的高度为该值的倍数。

如果为 null 或 0.0，子组件的高度将不受约束。

该值不能为负数。

### stepWidth

如果非 null，强制子组件的宽度为该值的倍数。

如果为 null 或 0.0，子组件的宽度将与其最大固有宽度相同。

该值不能为负数。

另请参阅：

- [RenderBox.getMaxIntrinsicWidth]，它定义了组件最大固有宽度的通用概念。
