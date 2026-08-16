---
title: TwoDimensionalViewport
slug: TwoDimensionalViewport-class
---

一个可以透过它查看更大内容中一部分的组件，通常与 [TwoDimensionalScrollable] 结合使用。

[TwoDimensionalViewport] 是二维滚动机制中承担视觉展示工作的核心部分。它根据自身尺寸以及给定的 [horizontalOffset] 和 [verticalOffset] 显示其子级的一个子集。随着偏移量的变化，透过该 viewport 可见的子级也会不同。

子类必须实现 [createRenderObject] 和 [updateRenderObject]。这两个方法都要求渲染对象为 [RenderTwoDimensionalViewport] 的子类。此类会创建自己的 [RenderObjectElement]，该对象已经实现了 [TwoDimensionalChildManager]，这意味着子类应将 [BuildContext] 转换后作为 child manager 提供给 [RenderTwoDimensionalViewport]。

{@tool snippet}
下面是 [TwoDimensionalViewport] 的一个子类实现示例，`SimpleTwoDimensionalViewport`。`RenderSimpleTwoDimensionalViewport` 是 [RenderTwoDimensionalViewport] 的子类。

```dart
class SimpleTwoDimensionalViewport extends TwoDimensionalViewport {
  const SimpleTwoDimensionalViewport({
    super.key,
    required super.verticalOffset,
    required super.verticalAxisDirection,
    required super.horizontalOffset,
    required super.horizontalAxisDirection,
    required super.delegate,
    required super.mainAxis,
    super.scrollCacheExtent,
    super.clipBehavior = Clip.hardEdge,
  });

  @override
  RenderSimpleTwoDimensionalViewport createRenderObject(BuildContext context) {
    return RenderSimpleTwoDimensionalViewport(
      horizontalOffset: horizontalOffset,
      horizontalAxisDirection: horizontalAxisDirection,
      verticalOffset: verticalOffset,
      verticalAxisDirection: verticalAxisDirection,
      mainAxis: mainAxis,
      delegate: delegate,
      childManager: context as TwoDimensionalChildManager,
      scrollCacheExtent: scrollCacheExtent,
      clipBehavior: clipBehavior,
    );
  }

  @override
  void updateRenderObject(BuildContext context, RenderSimpleTwoDimensionalViewport renderObject) {
    renderObject
      ..horizontalOffset = horizontalOffset
      ..horizontalAxisDirection = horizontalAxisDirection
      ..verticalOffset = verticalOffset
      ..verticalAxisDirection = verticalAxisDirection
      ..mainAxis = mainAxis
      ..delegate = delegate
      ..scrollCacheExtent = scrollCacheExtent
      ..clipBehavior = clipBehavior;
  }
}
```

{@end-tool}

另请参阅：

- [Viewport]，此组件在只沿一个维度滚动时的对应组件。

## 构造函数

### new

```dart
const TwoDimensionalViewport({
  Key? key,
  required ViewportOffset verticalOffset,
  required AxisDirection verticalAxisDirection,
  required ViewportOffset horizontalOffset,
  required AxisDirection horizontalAxisDirection,
  required TwoDimensionalChildDelegate delegate,
  required Axis mainAxis,
  double? cacheExtent,
  CacheExtentStyle? cacheExtentStyle,
  ScrollCacheExtent? scrollCacheExtent,
  Clip clipBehavior = Clip.hardEdge,
})
```

为在水平和垂直两个维度上延伸并滚动的 [RenderBox] 对象创建一个 viewport。

该 viewport 会监听 [horizontalOffset] 和 [verticalOffset]，这意味着当偏移量变化时，此组件无需重建。

## 实例属性

### cacheExtent

{@macro flutter.rendering.RenderViewportBase.cacheExtent}

### cacheExtentStyle

{@macro flutter.rendering.RenderViewportBase.cacheExtentStyle}

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

### delegate

为 [TwoDimensionalViewport] 提供子级的 delegate。

### horizontalAxisDirection

[horizontalOffset] 的 [ViewportOffset.pixels] 增大的方向。

例如，如果轴方向为 [AxisDirection.right]，则滚动偏移量为零时位于 viewport 左侧，并向 viewport 右侧递增。

必须是 [AxisDirection.left] 或 [AxisDirection.right]，与 [Axis.horizontal] 相对应。

### horizontalOffset

viewport 内容中应在水平轴上可见的部分。

[ViewportOffset.pixels] 值决定了 viewport 用来选择要显示哪部分内容的滚动偏移量。当用户在水平方向滚动 viewport 时，此值会发生变化，进而改变所显示的内容。

通常是一个 [ScrollPosition]。

### mainAxis

两个轴中的主轴。

用于确定 viewport 子级的绘制顺序。当主轴为 [Axis.vertical] 时，子级会根据其关联的 [ChildVicinity] 按行主序绘制；当主轴为 [Axis.horizontal] 时，子级会按列主序绘制。

### scrollCacheExtent

{@macro flutter.rendering.RenderViewportBase.scrollCacheExtent}

### verticalAxisDirection

[verticalOffset] 的 [ViewportOffset.pixels] 增大的方向。

例如，如果轴方向为 [AxisDirection.down]，则滚动偏移量为零时位于 viewport 顶部，并向 viewport 底部递增。

必须是 [AxisDirection.down] 或 [AxisDirection.up]，与 [Axis.vertical] 相对应。

### verticalOffset

viewport 内容中应在垂直轴上可见的部分。

[ViewportOffset.pixels] 值决定了 viewport 用来选择要显示哪部分内容的滚动偏移量。当用户在垂直方向滚动 viewport 时，此值会发生变化，进而改变所显示的内容。

通常是一个 [ScrollPosition]。
