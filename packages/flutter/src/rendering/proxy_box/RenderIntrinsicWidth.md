---
title: RenderIntrinsicWidth
slug: RenderIntrinsicWidth-class
---

将子组件的尺寸调整为其最大固有宽度。

例如，当可用宽度不受限制、而你希望一个原本会试图无限扩展的子组件改为调整成更合理的宽度时，此类就很有用。

此对象传递给其子组件的约束会遵循父组件的约束，因此如果约束不足以满足子组件的最大固有宽度，子组件获得的宽度就会比原本应有的更小。同样，如果最小宽度约束大于子组件的最大固有宽度，子组件获得的宽度就会比原本应有的更大。

如果 [stepWidth] 不为 null，子组件的宽度会被吸附为 [stepWidth] 的整数倍。类似地，如果 [stepHeight] 不为 null，子组件的高度会被吸附为 [stepHeight] 的整数倍。

此类的开销相对较大，因为它会在最终布局阶段之前额外添加一次试探性的布局过程。应尽量避免使用它。在最坏情况下，此渲染对象可能导致布局复杂度相对于树的深度达到 O(N²)。

另请参阅：

- [Align]，一个在自身范围内对齐子组件的组件。可用它放宽传递给 [RenderIntrinsicWidth] 的约束，使 [RenderIntrinsicWidth] 的子组件可以小于其父组件。
- [Row]，与 [CrossAxisAlignment.stretch] 搭配使用时，可以只放宽传递给 [RenderIntrinsicWidth] 的宽度约束，使 [RenderIntrinsicWidth] 的子组件宽度可以小于其父组件。

## 构造函数

### new

```dart
RenderIntrinsicWidth({
  double? stepWidth,
  double? stepHeight,
  RenderBox? child,
})
```

创建一个将自身尺寸调整为子组件固有宽度的渲染对象。

如果 [stepWidth] 不为 null，则必须 > 0.0。类似地，如果 [stepHeight] 不为 null，则必须 > 0.0。

## 实例属性

### stepHeight

无设置器
如果不为 null，则强制子组件的高度为此值的整数倍。

此值必须为 null 或 > 0.0。

### stepWidth

无设置器
如果不为 null，则强制子组件的宽度为此值的整数倍。

此值必须为 null 或 > 0.0。
