---
title: SliverGeometry
slug: SliverGeometry-class
---

描述一个 [RenderSliver] 所占用的空间量。

sliver 可以以多种不同方式占用空间，这也是此类包含多个值的原因。

## 构造函数

### new

```dart
const SliverGeometry({
  double scrollExtent = 0.0,
  double paintExtent = 0.0,
  double paintOrigin = 0.0,
  double? layoutExtent,
  double maxPaintExtent = 0.0,
  double maxScrollObstructionExtent = 0.0,
  double? crossAxisExtent,
  double? hitTestExtent,
  bool? visible,
  bool hasVisualOverflow = false,
  double? scrollOffsetCorrection,
  double? cacheExtent,
})
```

创建一个描述 sliver 占用空间量的对象。

如果 [layoutExtent] 参数为空，[layoutExtent] 默认为 [paintExtent]。如果 [hitTestExtent] 参数为空，[hitTestExtent] 默认为 [paintExtent]。如果 [visible] 为空，[visible] 默认取决于 [paintExtent] 是否大于零。

## 静态属性

### zero

一个不占用任何空间的 sliver。

## 实例属性

### cacheExtent

该 sliver 在 [SliverConstraints.remainingCacheExtent] 中消耗的像素数。

此值应等于或大于 [layoutExtent]，因为该 sliver 总是至少从 [SliverConstraints.remainingCacheExtent] 中消耗 [layoutExtent] 这么多，如果它落入视口的缓存区域，可能消耗得更多。

另请参阅：

- [RenderViewport.cacheExtent]，其中描述了视口缓存区域的相关内容。

### crossAxisExtent

分配给交叉轴的空间量。

此值通常为空，除非它与 [SliverConstraints.crossAxisExtent] 不同。如果为空，则认为该 sliver 的交叉轴范围与 [SliverConstraints.crossAxisExtent] 相同。这是因为 sliver 通常会消耗交叉轴方向上全部可用的范围。

另请参阅：

- [SliverConstrainedCrossAxis]，其中给出了一个交叉轴范围小于所给约束的 sliver 示例。
- [SliverCrossAxisGroup]，其中给出了一个利用此 [crossAxisExtent] 来布局其子级的 sliver 示例。

### hasVisualOverflow

该 sliver 是否存在视觉溢出。

默认为 false，意味着视口不需要裁剪其子级。如果任何 sliver 存在视觉溢出，视口会对其子级施加裁剪。

### hitTestExtent

从该 sliver 开始绘制的位置，到它应接受命中测试的底部之间的距离。

此值必须介于零和 [paintExtent] 之间，默认为 [paintExtent]。

### layoutExtent

从该 sliver 第一个可见部分，到下一个 sliver 第一个可见部分之间的距离，假设下一个 sliver 的 [SliverConstraints.scrollOffset] 为零。

此值必须介于零和 [paintExtent] 之间，默认为 [paintExtent]。

在该 sliver 位于视口之外时，此值通常为 0；随着该 sliver 被滚入或滚出视口，此值会从 0 增长，或减小到 0——除非该 sliver 想要实现某种特殊效果，在自身尚未滚入视口之前就提前推动后续 sliver 的布局起始位置。

### maxPaintExtent

假设 [SliverConstraints.remainingPaintExtent] 为无穷大，该 sliver 能够提供的（估算）总绘制范围。

用于实现收缩包裹（shrink-wrapping）的视口。

根据定义，此值不能小于 [paintExtent]。

### maxScrollObstructionExtent

如果该 sliver 被固定在边缘，它能够缩减可滚动内容区域的最大范围。

永远不会被固定在边缘的 sliver 应返回零。

固定的应用栏就是一个使用此设置的例子：当应用栏固定在顶部时，内容实际可滚动的区域会因应用栏的高度而缩减。

### paintExtent

在当前视口中，该 sliver 为渲染覆盖全部或部分 [SliverConstraints.remainingPaintExtent] 的那部分内容所占用的当前可见视觉空间量。

此值不影响下一个 sliver 的定位。换句话说，如果此值为 100 而 [layoutExtent] 为 0，通常放在它后面的 sliver 在绘制时最终仍会绘制在相同的 100 像素空间内。

此值必须介于零和 [SliverConstraints.remainingPaintExtent] 之间。

在该 sliver 位于视口之外时，此值通常为 0；随着该 sliver 被滚入或滚出视口，此值会从 0 增长，或减小到 0——除非该 sliver 想要实现某种特殊效果，即便已滚出视口也仍然进行绘制。

此值会参与计算下一个 sliver 的 [SliverConstraints.overlap]。

### paintOrigin

该 sliver 第一个可见部分相对于其布局位置的视觉位置。

例如，如果该 sliver 希望在其布局位置之前进行视觉绘制，则 [paintOrigin] 为负值。该 sliver 用于绘制的坐标系是相对于此 [paintOrigin] 的。换句话说，调用 [RenderSliver.paint] 时，传入的 [Offset] 的 (0, 0) 位置就位于此 [paintOrigin] 处。

[paintOrigin] 本身所使用的坐标系，是相对于该 sliver 布局位置的起点，而不是相对于它在视口中的当前位置。换句话说，在典型的滚动场景中，[paintOrigin] 始终保持为常量 0.0，而不会随着该 sliver 滚过视口而从 0.0 变化到 [SliverConstraints.viewportMainAxisExtent]。

此值不影响后续 sliver 的布局：下一个 sliver 仍然会被放置在该 sliver 布局位置之后 [layoutExtent] 处。但此值会影响计算下一个 sliver 的 [SliverConstraints.overlap] 时，[paintExtent] 范围的测量起点。

默认为 0.0，意味着 sliver 默认从其布局位置开始绘制。

### scrollExtent

该 sliver 拥有内容的（估算）总可滚动范围。

这是用户需要滚动多少距离才能从该 sliver 的起点到达终点。

此值用于计算可滚动区域中所有 sliver 的 [SliverConstraints.scrollOffset]，因此无论该 sliver 当前是否在视口中，都应提供此值。

在典型的滚动场景中，[scrollExtent] 在整个滚动过程中对某个 sliver 而言是恒定的，而 [paintExtent] 和 [layoutExtent] 会从屏幕外时的 `0`，逐渐变化到该 sliver 部分滚入和滚出屏幕过程中 `0` 到 [scrollExtent] 之间的值，并在该 sliver 完全处于屏幕上时等于 [scrollExtent]。不过，这些关系是可以自定义的，以实现更多特殊效果。

如果布局期间提供的 [paintExtent] 小于 [SliverConstraints.remainingPaintExtent]，此值就必须准确。

### scrollOffsetCorrection

如果 [RenderSliver.performLayout] 返回后此值非零，则父级会调整滚动偏移量，然后重新运行父级的整个布局过程。

当此值非零时，[RenderSliver] 不需要在构造 [SliverGeometry] 时计算其余的值，也不需要对其子级调用 [RenderObject.layout]，因为在应用 [SliverConstraints.scrollOffset] 修正之后，同一帧内会再次对该 sliver 调用 [RenderSliver.performLayout]，届时才计算正确的 [SliverGeometry] 及其子级的布局。

如果父级本身也是一个 [RenderSliver]，它必须在自身的 [RenderSliver.geometry] 属性中传播此值，直到某个会根据此值调整自身偏移量的视口为止。

### visible

是否应绘制该 sliver。

默认情况下，如果 [paintExtent] 大于零则为 true，如果 [paintExtent] 为零则为 false。

## 实例方法

### copyWith

```dart
SliverGeometry copyWith({
  double? scrollExtent,
  double? paintExtent,
  double? paintOrigin,
  double? layoutExtent,
  double? maxPaintExtent,
  double? maxScrollObstructionExtent,
  double? crossAxisExtent,
  double? hitTestExtent,
  bool? visible,
  bool? hasVisualOverflow,
  double? cacheExtent,
})
```

创建此对象的一个副本，并用给定的值替换指定字段。

### debugAssertIsValid

```dart
bool debugAssertIsValid({
  InformationCollector? informationCollector,
})
```

断言此 geometry 内部是一致的。

如果禁用了断言，则此方法不执行任何操作。始终返回 true。
