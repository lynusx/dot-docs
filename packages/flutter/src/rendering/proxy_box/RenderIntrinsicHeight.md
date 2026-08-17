---
title: RenderIntrinsicHeight
slug: RenderIntrinsicHeight-class
---

将子组件的尺寸调整为其固有高度。

例如，当可用高度不受限制、而你希望一个原本会试图无限扩展的子组件改为调整成更合理的高度时，此类就很有用。

此对象传递给其子组件的约束会遵循父组件的约束，因此如果约束不足以满足子组件的最大固有高度，子组件获得的高度就会比原本应有的更小。同样，如果最小高度约束大于子组件的最大固有高度，子组件获得的高度就会比原本应有的更大。

此类的开销相对较大，因为它会在最终布局阶段之前额外添加一次试探性的布局过程。应尽量避免使用它。在最坏情况下，此渲染对象可能导致布局复杂度相对于树的深度达到 O(N²)。

另请参阅：

- [Align]，一个在自身范围内对齐子组件的组件。可用它放宽传递给 [RenderIntrinsicHeight] 的约束，使 [RenderIntrinsicHeight] 的子组件可以小于其父组件。
- [Column]，与 [CrossAxisAlignment.stretch] 搭配使用时，可以只放宽传递给 [RenderIntrinsicHeight] 的高度约束，使 [RenderIntrinsicHeight] 的子组件高度可以小于其父组件。

## 构造函数

### new

```dart
RenderIntrinsicHeight({RenderBox? child})
```

创建一个将自身尺寸调整为子组件固有高度的渲染对象。
