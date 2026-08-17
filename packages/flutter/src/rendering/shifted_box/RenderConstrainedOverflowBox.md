---
title: RenderConstrainedOverflowBox
slug: RenderConstrainedOverflowBox-class
---

一个渲染对象，它对子组件施加的约束不同于从父级获得的约束，可能允许子组件溢出父级。

渲染溢出盒（render overflow box）会将渲染盒协议中的大多数函数代理给其子组件，但在对子组件进行布局时，它会基于 minWidth、maxWidth、minHeight 和 maxHeight 字段传递约束，而不是仅仅传入父级的约束。具体来说，对于这些字段中不为 null 的每一个字段，它都会用该字段给出的约束覆盖父级给出的约束中与之等效的字段。然后，它会根据父级约束的 maxWidth 和 maxHeight 来调整自身尺寸，而忽略子组件的尺寸。

例如，如果希望一个盒子无论渲染在何处，其高度始终为 50 像素，可以将其包裹在一个 RenderConstrainedOverflowBox 中，并将 minHeight 和 maxHeight 都设置为 50.0。一般来说，为了避免命中测试方面出现令人困惑的行为，通常应将 RenderConstrainedOverflowBox 包裹在 RenderClipRect 中。

子组件根据 [alignment] 进行定位。要在较大的父级中定位较小的子组件，应使用 [RenderPositionedBox] 和 [RenderConstrainedBox]，而不是 RenderConstrainedOverflowBox。

另请参阅：

- [RenderConstraintsTransformBox]，一个渲染对象，它会先对约束应用任意变换，再用新约束调整子组件的尺寸，并将任何溢出视为错误。
- [RenderSizedOverflowBox]，一个具有特定尺寸的渲染对象，但会将其原始约束传递给子组件，并允许子组件溢出。

## 构造函数

### new

```dart
RenderConstrainedOverflowBox({
  RenderBox? child,
  double? minWidth,
  double? maxWidth,
  double? minHeight,
  double? maxHeight,
  OverflowBoxFit fit = OverflowBoxFit.max,
  AlignmentGeometry alignment,
  TextDirection? textDirection,
})
```

创建一个允许其子组件溢出自身的渲染对象。

## 实例属性

### fit

无设置器（setter）
调整渲染对象尺寸的方式。

这仅在子组件确实未溢出的场景下才会产生影响。如果设置为 [OverflowBoxFit.deferToChild]，渲染对象会在父级约束范围内将自身尺寸调整为与其子组件的尺寸相匹配；如果未设置子组件，则将自身尺寸调整为父级所允许的最小尺寸。如果设置为 [OverflowBoxFit.max]（默认值），渲染对象会将自身尺寸调整为父级所允许的最大尺寸。

### maxHeight

无设置器（setter）
给子组件的最大高度约束。将其设置为 null（默认值）则改用来自父级的约束。

### maxWidth

无设置器（setter）
给子组件的最大宽度约束。将其设置为 null（默认值）则改用来自父级的约束。

### minHeight

无设置器（setter）
给子组件的最小高度约束。将其设置为 null（默认值）则改用来自父级的约束。

### minWidth

无设置器（setter）
给子组件的最小宽度约束。将其设置为 null（默认值）则改用来自父级的约束。
