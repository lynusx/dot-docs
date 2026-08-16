---
title: RenderTwoDimensionalViewport
slug: RenderTwoDimensionalViewport-class
---

用于查看沿两个维度滚动的渲染对象的基类。

viewport 监听两个 [ViewportOffset]，它们决定了可见内容。

子类必须实现 [layoutChildSequence]，并调用 [buildOrObtainChildFor] 来管理该 viewport 的子级。

子类不应重写 [performLayout]，因为它在调用 [layoutChildSequence] 前后都会处理相关的维护工作。

## 构造函数

### new

```dart
RenderTwoDimensionalViewport({
  required ViewportOffset horizontalOffset,
  required AxisDirection horizontalAxisDirection,
  required ViewportOffset verticalOffset,
  required AxisDirection verticalAxisDirection,
  required TwoDimensionalChildDelegate delegate,
  required Axis mainAxis,
  required TwoDimensionalChildManager childManager,
  @Deprecated(
    'Use scrollCacheExtent instead. '
    'This feature was deprecated after v3.41.0-0.0.pre.',
  )
  double? cacheExtent,
  @Deprecated(
    'Use scrollCacheExtent instead. '
    'This feature was deprecated after v3.41.0-0.0.pre.',
  )
  CacheExtentStyle? cacheExtentStyle,
  ScrollCacheExtent? scrollCacheExtent,
  Clip clipBehavior = Clip.hardEdge,
})
```

为子类初始化字段。

[cacheExtent] 如果为 null，则默认为 [RenderAbstractViewport.defaultCacheExtent]。

## 静态方法

### showInViewport

```dart
Rect? showInViewport({
  RenderObject? descendant,
  Rect? rect,
  required RenderTwoDimensionalViewport viewport,
  Duration duration = Duration.zero,
  Curve curve = Curves.ease,
  AxisDirection? axisDirection,
})
```

通过操作 [ViewportOffset]，使给定 `viewport` 中给定 `descendant`（的一部分）在该 `viewport` 的一个或两个维度上完全可见。

`axisDirection` 决定 `descendant` 会从哪些轴上被显现出来。当 `axisDirection` 为 null 时，两个轴都会被更新以显现该后代。

可选参数 `rect` 描述了 `descendant` 中应在 viewport 中显示的区域。如果 `rect` 为 null，则整个 `descendant` 都会被显现。`rect` 参数是相对于 `descendant` 的坐标系解释的。

返回的 [Rect] 描述了 `descendant` 或 `rect` 被显现后在 viewport 中的新位置。完整定义请参阅 [RevealedOffset.rect]。

参数 `viewport` 是必需的，不能为 null。如果 `descendant` 为 null，则此方法为空操作，并返回 `rect`。

如果 `descendant` 和 `rect` 都为 null，则返回 null，因为没有需要在 viewport 中显示的内容。

`duration` 参数可以设置为非零值，以便用 `curve` 定义的动画将目标对象带入 viewport。

另请参阅：

- [RenderObject.showOnScreen]，[RenderTwoDimensionalViewport] 重写了它，将其委托给此方法。

## 实例属性

### cacheExtent

无 setter
{@macro flutter.rendering.RenderViewportBase.cacheExtent}

### cacheExtentStyle

无 setter
{@macro flutter.rendering.RenderViewportBase.cacheExtentStyle}

### clipBehavior

无 setter
{@macro flutter.material.Material.clipBehavior}

### delegate

无 setter
为 viewport 中的布局提供子级。

### didResize

无 setter
子类应使用此属性来使 viewport 的任何缓存指标失效。

当 viewport 已被调整大小时，此值会被设为 true，表明任何缓存的尺寸都已失效。

在 performLayout 之后，该值会被设为 false，直到 viewport 的尺寸在 [performResize] 中再次发生变化。

子类不要求必须使用此值，但可以借助它在多次布局调用之间安全地缓存布局信息。

### firstChild

无 setter
按照 [mainAxis] 的遍历顺序，viewport 中的第一个子级。

{@template flutter.rendering.twoDimensionalViewport.paintOrder}
[mainAxis] 与每个子级的 [ChildVicinity] 相关联，以行主序或列主序绘制子级。

默认情况下，[mainAxis] 为 [Axis.vertical]，这会产生行主序的绘制顺序，即先遍历水平方向的各个索引，再前进到下一个垂直索引。
{@endtemplate}

在 [layoutChildSequence] 执行期间，此值为 null，因为子级要在布局完成后才会被整理为正确的顺序。重写 [paint] 以按正确顺序绘制子级时可以用到此值。

### horizontalAxisDirection

无 setter
[horizontalOffset] 增大的方向。

例如，如果轴方向为 [AxisDirection.right]，则滚动偏移量为零时位于 viewport 左侧，并向 viewport 右侧递增。

### horizontalOffset

无 setter
viewport 内容中应在水平轴上可见的部分。

[ViewportOffset.pixels] 值决定了 viewport 用来选择要显示哪部分内容的滚动偏移量。当用户在水平方向滚动 viewport 时，此值会发生变化，进而改变所显示的内容。

通常是一个 [ScrollPosition]。

### lastChild

无 setter
按照 [mainAxis] 的遍历顺序，viewport 中的最后一个子级。

{@macro flutter.rendering.twoDimensionalViewport.paintOrder}

在 [layoutChildSequence] 执行期间，此值为 null，因为子级要在布局完成后才会被整理为正确的顺序。重写 [paint] 以按正确顺序绘制子级时可以用到此值。

### mainAxis

无 setter
两个维度中的主轴。

子类可以借助它来确定绘制顺序、行主序/列主序等访问模式，或命中测试的优先级。

另请参阅：

- [TwoDimensionalScrollView]，它将 [PrimaryScrollController] 赋给 [TwoDimensionalScrollView.mainAxis]，并共享此值。

### needsDelegateRebuild

无 setter
子类应使用此属性来使来自 [delegate] 的任何缓存数据失效。

此值在 [layoutChildSequence] 之后会被设为 false。如果调用 [markNeedsLayout] 时将 `withDelegateRebuild` 设为 true，那么此值会被更新为 true，表示在下一次调用 [layoutChildSequence] 时需要更新任何缓存的 delegate 信息。

子类不要求必须使用此值，但可以借助它在多次布局调用之间安全地缓存布局信息。

### scrollCacheExtent

无 setter
{@macro flutter.rendering.RenderViewportBase.scrollCacheExtent}

### verticalAxisDirection

无 setter
[verticalOffset] 增大的方向。

例如，如果轴方向为 [AxisDirection.down]，则滚动偏移量为零时位于 viewport 顶部，并向 viewport 底部递增。

### verticalOffset

无 setter
viewport 内容中应在垂直轴上可见的部分。

[ViewportOffset.pixels] 值决定了 viewport 用来选择要显示哪部分内容的滚动偏移量。当用户在垂直方向滚动 viewport 时，此值会发生变化，进而改变所显示的内容。

通常是一个 [ScrollPosition]。

### viewportDimension

无 setter
viewport 的尺寸。

此 [Size] 表示可见区域的宽度和高度。

## 实例方法

### buildOrObtainChildFor

```dart
RenderBox? buildOrObtainChildFor(ChildVicinity vicinity)
```

返回给定 [ChildVicinity] 对应的子级，应在 [layoutChildSequence] 中调用，以便实例化或获取子级。

如果子级尚未构建，此方法会构建它；如果子级已存在（无论是上一帧的一部分，还是被保活的），则会复用它。

给定 [ChildVicinity] 的子级会被插入到活动子级列表中，因此应当是可见的，或者包含在 [cacheExtent] 范围内。

### childAfter

```dart
RenderBox? childAfter(RenderBox child)
```

按照 [mainAxis] 的遍历顺序，子级列表中位于给定子级之后的下一个子级。

{@macro flutter.rendering.twoDimensionalViewport.paintOrder}

重写 [paint] 以按正确顺序绘制子级时，此方法很有用。

### childBefore

```dart
RenderBox? childBefore(RenderBox child)
```

按照 [mainAxis] 的遍历顺序，子级列表中位于给定子级之前的上一个子级。

{@macro flutter.rendering.twoDimensionalViewport.paintOrder}

重写 [paint] 以按正确顺序绘制子级时，此方法很有用。

### computeAbsolutePaintOffsetFor

```dart
Offset computeAbsolutePaintOffsetFor(
  RenderBox child, {
  required Offset layoutOffset,
})
```

给定 `child` 应绘制的偏移量。

返回的偏移量是从 viewport 内部的左上角到 `child` 绘制坐标系左上角的距离。

当 viewport 的一个或两个轴被反转时，这非常有用。子级的归一化布局偏移量会被用来相对于 [verticalAxisDirection] 和 [horizontalAxisDirection] 计算绘制偏移量。

### computeChildPaintExtent

```dart
Size computeChildPaintExtent(Offset layoutOffset, Size childSize)
```

计算子级中可见的部分，假设只有从两个维度的 [ViewportOffset.pixels] 到 [cacheExtent] 之间的区域是可见的，并且滚动偏移量与绘制偏移量之间的关系是线性的。

例如，如果每个 [ViewportOffset] 的滚动偏移量都为 100，此方法的参数描述了一个 [layoutOffset] 为 `Offset(50.0, 50.0)`、尺寸为 `Size(200.0, 200.0)` 的子级，那么返回值将为 `Size(150.0, 150.0)`，表示该子级的可见范围。

### debugThrowIfNotCheckingIntrinsics

```dart
bool debugThrowIfNotCheckingIntrinsics()
```

如果在调试模式下且未处于 [RenderObject.debugCheckingIntrinsics] 模式，则抛出一个异常，说明该对象不支持返回固有尺寸（intrinsic dimensions）。

[computeMinIntrinsicWidth] 等方法会使用此方法，因为 viewport 通常不支持返回固有尺寸。相关讨论请参阅 [computeMinIntrinsicWidth]。

### getChildFor

```dart
RenderBox? getChildFor(covariant ChildVicinity vicinity)
```

返回位于给定 [ChildVicinity] 处的活动子级（如果存在）。

子类可以借助此方法访问当前活动的子级，以使用它们的尺寸或 [TwoDimensionalViewportParentData]，例如在重写 [paint] 方法时。

如果给定 [ChildVicinity] 没有活动子级，则返回 null。

### layoutChildSequence

```dart
void layoutChildSequence()
```

[performLayout] 的主要工作方法。

子类必须实现此方法来布局 viewport 的子级。必须在此方法执行期间设置 [TwoDimensionalViewportParentData.layoutOffset]，以便子级在绘制时能够被正确定位。此外，viewport 的子级在布局时必须预期父级（即此 viewport）会用到它们的尺寸。

```dart
child.layout(constraints, parentUsesSize: true);
```

用于创建和获取子级的主要方法是 [buildOrObtainChildFor]，它接受一个供 [TwoDimensionalChildDelegate] 使用的 [ChildVicinity]。如果 delegate 未能为给定的 vicinity 提供子级，该方法会返回 null；否则会返回该子级的 [RenderBox]。

[layoutChildSequence] 执行完毕后，任何未被获取的剩余子级都会被释放。

### parentDataOf

```dart
TwoDimensionalViewportParentData parentDataOf(RenderBox child)
```

用于获取并转换 viewport 子级的 [ParentData] 的便捷方法。

子级的 [ParentData] 必须是 [TwoDimensionalViewportParentData] 类型，或其子类。

### updateChildPaintData

```dart
void updateChildPaintData(RenderBox child)
```

在 [layoutChildSequence] 之后调用，用于计算该子级的 [TwoDimensionalViewportParentData.paintOffset] 和 [TwoDimensionalViewportParentData._paintExtent]。
