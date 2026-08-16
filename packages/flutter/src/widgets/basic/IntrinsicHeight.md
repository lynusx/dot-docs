---
title: IntrinsicHeight
slug: IntrinsicHeight-class
---

一个将子组件调整为其固有高度（intrinsic height）的组件。

举例来说，这个类在存在无限高度可用、而你希望原本会试图无限扩展的子组件改为调整为更合理高度时非常有用。此外，在 [IntrinsicHeight] 内部放置一个 [Row]，可以让该 [Row] 的所有子组件都达到最高子组件的高度。

该组件传递给其子组件的约束会遵循父组件的约束，因此如果约束不足以满足子组件的最大固有高度，子组件获得的高度就会比原本更小。同样，如果最小高度约束大于子组件的最大固有高度，子组件获得的高度就会比原本更大。

这个类的开销相对较大，因为它会在最终布局阶段之前额外增加一次试探性的布局过程。请尽量避免使用它。在最坏情况下，该组件可能导致布局复杂度相对于树的深度达到 O(N²)。

另请参阅：

- [Align]，一个在自身范围内对齐其子组件的组件。它可用于放松传递给 [RenderIntrinsicHeight] 的约束，使 [RenderIntrinsicHeight] 的子组件可以比其父组件更小。
- [Column]，当与 [CrossAxisAlignment.stretch] 搭配使用时，可用于仅放松传递给 [RenderIntrinsicHeight] 的高度约束，使 [RenderIntrinsicHeight] 子组件的高度可以比其父组件更小。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const IntrinsicHeight({Key? key, Widget? child})
```

创建一个将子组件调整为其固有高度的组件。

这个类的开销相对较大，请尽量避免使用它。
