---
title: RenderViewportBase
slug: RenderViewportBase-class
---

一个内部尺寸大于外部尺寸的渲染对象的基类。

此渲染对象为在 [RenderBox] 内部承载 [RenderSliver] 渲染对象的渲染对象提供了共享代码。视口建立了一个 [axisDirection]，用于确定 Sliver 坐标系的方向，该坐标系基于滚动偏移量而非笛卡尔坐标。

视口还会监听 [offset]，该值决定了传入 Sliver 布局协议的 [SliverConstraints.scrollOffset] 输入。

子类通常会重写 [performLayout]，并调用 [layoutChildSequence]，可能会多次调用。

另请参阅：

- [RenderSliver]，进一步说明了 Sliver 协议。
- [RenderBox]，进一步说明了 Box 协议。
- [RenderSliverToBoxAdapter]，允许将 [RenderBox] 对象放置在 [RenderSliver] 内部（与此类相反）。

## 构造函数

### new

```dart
RenderViewportBase({
  AxisDirection axisDirection = AxisDirection.down,
  required AxisDirection crossAxisDirection,
  required ViewportOffset offset,
  @Deprecated(
    'Use scrollCacheExtent instead. '
    'This feature was deprecated after v3.41.0-0.0.pre.',
  )
  double? cacheExtent,
  @Deprecated(
    'Use scrollCacheExtent instead. '
    'This feature was deprecated after v3.41.0-0.0.pre.',
  )
  CacheExtentStyle cacheExtentStyle = CacheExtentStyle.pixel,
  ScrollCacheExtent? scrollCacheExtent,
  SliverPaintOrder paintOrder = SliverPaintOrder.firstIsTop,
  Clip clipBehavior = Clip.hardEdge,
})
```

为子类初始化各字段。

[scrollCacheExtent] 设置了要缓存的可滚动内容的数量。

## 静态方法

### showInViewport

```dart
Rect? showInViewport({
  RenderObject? descendant,
  Rect? rect,
  required RenderAbstractViewport viewport,
  required ViewportOffset offset,
  Duration duration = Duration.zero,
  Curve curve = Curves.ease,
})
```

通过操纵提供的 [ViewportOffset] `offset`，使给定 `viewport` 的给定 `descendant`（的部分区域）在 `viewport` 中完全可见。

可选参数 `rect` 描述了应在视口中显示 `descendant` 的哪个区域。如果 `rect` 为 null，则会显示整个 `descendant`。`rect` 参数以 `descendant` 的坐标系来解释。

返回的 [Rect] 描述了 `descendant` 或 `rect` 在被显示后，在视口中的新位置。有关此 [Rect] 的完整定义，请参阅 [RevealedOffset.rect]。

如果 `descendant` 为 null，此操作不产生任何效果，并返回 `rect`。

如果 `descendant` 和 `rect` 都为 null，则返回 null，因为没有需要在视口中显示的内容。

`duration` 参数可设置为非零值，以按 `curve` 定义的动画将目标对象带入视口。

另请参阅：

- [RenderObject.showOnScreen]，被 [RenderViewportBase] 和 [SingleChildScrollView] 的渲染器重写，用于委托给此方法。

## 实例属性

### axis

无设置器
视口滚动所沿的轴。

举例来说，如果 [axisDirection] 为 [AxisDirection.down]，则 [axis] 为 [Axis.vertical]，视口会垂直滚动。

### axisDirection

无设置器
[SliverConstraints.scrollOffset] 增大的方向。

举例来说，如果 [axisDirection] 为 [AxisDirection.down]，则滚动偏移量为零时位于视口顶部，并向视口底部方向增大。

### cacheExtent

无设置器
{@template flutter.rendering.RenderViewportBase.cacheExtent}
已弃用。请改用 [scrollCacheExtent]。
{@endtemplate}

### cacheExtentStyle

无设置器
{@template flutter.rendering.RenderViewportBase.cacheExtentStyle}
已弃用。请改用 [scrollCacheExtent]。
{@endtemplate}

### childrenInHitTestOrder

无设置器
提供一个可迭代对象，用于按命中测试应使用的顺序遍历视口的子组件。

此顺序应为 [childrenInPaintOrder] 的逆序。

### childrenInPaintOrder

无设置器
提供一个可迭代对象，用于按应绘制的顺序遍历视口的子组件。

此顺序应为 [childrenInHitTestOrder] 的逆序。

### clipBehavior

无设置器
{@macro flutter.material.Material.clipBehavior}

默认值为 [Clip.hardEdge]。

### crossAxisDirection

无设置器
子组件在交叉轴上应排列的方向。

举例来说，如果 [axisDirection] 为 [AxisDirection.down]，当环境 [TextDirection] 为 [TextDirection.rtl] 时，此属性通常为 [AxisDirection.left]；当环境 [TextDirection] 为 [TextDirection.ltr] 时，则通常为 [AxisDirection.right]。

### hasVisualOverflow

无设置器
如果 [paint] 不进行裁剪，此视口的内容是否会绘制到视口边界之外。

此属性支持一种优化：当已知视口内容完全在视口边界内绘制时，[paint] 可以跳过对内容的裁剪应用。

### indexOfFirstChild

无设置器
视口第一个子组件相对于 center 子组件的索引。

举例来说，center 子组件的索引为零，而逆向生长方向上的第一个子组件的索引为 -1。

### offset

无设置器
视口内应显示内容的哪一部分。

[offset] 的 [ViewportOffset.pixels] 值决定了视口用于选择要显示哪部分内容的滚动偏移量。当用户滚动视口时，此值会发生变化，从而改变所显示的内容。

### paintOrder

无设置器
{@template flutter.rendering.RenderViewportBase.paintOrder}
绘制各 Sliver 的顺序；等价于在 z 方向上排列它们的顺序。

无论 Sliver 按何种顺序绘制，它们都会按相反的顺序进行命中测试。

可以将其理解为 z 方向上的排序：最后绘制（最先命中测试）的 Sliver 处于最上层，因为如果发生重叠，它会覆盖其他 Sliver。类似地，最先绘制（最后命中测试）的 Sliver 处于最下层。
{@endtemplate}

默认值为 [SliverPaintOrder.firstIsTop]。

### scrollCacheExtent

无设置器
{@template flutter.rendering.RenderViewportBase.scrollCacheExtent}
视口在可见区域前后各有一块区域，用于缓存用户滚动时即将变为可见的项。

落在此缓存区域内的项即使尚未在屏幕上可见，也会被布局。[scrollCacheExtent] 描述了缓存区域在视口前缘之前及后缘之后各延伸多少。

视口会尝试用子组件覆盖的总范围为：前缘之前的 [scrollCacheExtent] + 主轴范围 + 后缘之后的 [scrollCacheExtent]。

该缓存区域还用于实现 iOS 上的隐式无障碍滚动：当无障碍焦点从可见视口内的一项移动到缓存区域中不可见的一项时，框架会通过（隐式的）滚动操作将该项带入视图。
{@endtemplate}

获取器永远不会返回 null，但该字段是可空的，因为设置器可被设为 null，以将该值重置为 [RenderAbstractViewport.defaultCacheExtent] 像素（此时 [ScrollCacheExtent.style] 必须为 [CacheExtentStyle.pixel]）。

另请参阅：

- [ScrollCacheExtent.style]，控制 [scrollCacheExtent] 的单位。

## 实例方法

### computeAbsolutePaintOffset

```dart
Offset computeAbsolutePaintOffset(
  RenderSliver child,
  double layoutOffset,
  GrowthDirection growthDirection,
)
```

给定 `child` 应被绘制的偏移量。

返回的偏移量是从视口内部的左上角到 `child` 绘制坐标系左上角的偏移。

另请参阅：

- [paintOffsetOf]，使用布局期间为子组件计算出的布局偏移量和生长方向。

### computeChildMainAxisPosition

```dart
double computeChildMainAxisPosition(
  RenderSliver child,
  double parentMainAxisPosition,
)
```

将 `parentMainAxisPosition` 转换为子组件的坐标系。

`parentMainAxisPosition` 是从视口边界的顶部边缘（对垂直视口而言）或左边缘（对水平视口而言）算起的距离。这描述了一条与视口主轴垂直的线，以下称为目标线。

子组件坐标系在主轴上的原点位于该子组件的前缘，由该子组件的 [SliverConstraints.axisDirection] 和 [SliverConstraints.growthDirection] 决定。

此方法返回从给定子组件前缘到上述目标线的距离。

（`parentMainAxisPosition` 不是从视口前缘算起，而始终是从顶部或左边缘算起。）

### debugThrowIfNotCheckingIntrinsics

```dart
bool debugThrowIfNotCheckingIntrinsics()
```

如果在调试模式下我们不处于 [RenderObject.debugCheckingIntrinsics] 模式，则抛出一个异常，说明该对象不支持返回固有尺寸。

此方法被 [computeMinIntrinsicWidth] 等方法使用，因为视口通常不支持返回固有尺寸。详见 [computeMinIntrinsicWidth] 处的讨论。

### describeSemanticsConfiguration

```dart
void describeSemanticsConfiguration(SemanticsConfiguration config)
```

重写
报告此节点的语义信息，例如用于无障碍功能。

[RenderViewportBase] 会将 [RenderViewport.useTwoPaneSemantics] 添加到提供的 [SemanticsConfiguration] 中，以支持子组件使用 [RenderViewport.excludeFromScrolling]。

具有值得关注的语义信息的子类应重写此方法。重写的子类应调用 `super.describeSemanticsConfiguration(config)`，以确保 [RenderViewport.useTwoPaneSemantics] 仍会被添加到 `config` 中。

另请参阅：

- [RenderObject.describeSemanticsConfiguration]，其中有关于不要脱离上下文修改 [SemanticsConfiguration] 的重要说明。

### labelForChild

```dart
String labelForChild(int index)
```

用于标识给定索引处子组件的简短字符串。

被 [debugDescribeChildren] 用于标注子组件。

### layoutChildSequence

```dart
double layoutChildSequence({
  required RenderSliver? child,
  required double scrollOffset,
  required double overlap,
  required double layoutOffset,
  required double remainingPaintExtent,
  required double mainAxisExtent,
  required double crossAxisExtent,
  required GrowthDirection growthDirection,
  required RenderSliver? Function(RenderSliver child) advance,
  required double remainingCacheExtent,
  required double cacheOrigin,
})
```

确定视口部分子组件的尺寸和位置。

此函数是子类中 `performLayout` 实现的核心工作函数。

布局从 `child` 开始，按照 `advance` 回调进行，并在 `advance` 返回 null 时停止。

- `scrollOffset` 是传给第一个子组件的 [SliverConstraints.scrollOffset]。对于后续子组件，滚动偏移量会按 [SliverGeometry.scrollExtent] 调整。
- `overlap` 是传给第一个子组件的 [SliverConstraints.overlap]。对于后续子组件，重叠量会按 [SliverGeometry.paintOrigin] 和 [SliverGeometry.paintExtent] 调整。
- `layoutOffset` 是放置第一个子组件的布局偏移量。对于后续子组件，布局偏移量会按 [SliverGeometry.layoutExtent] 更新。
- `remainingPaintExtent` 是传给第一个子组件的 [SliverConstraints.remainingPaintExtent]。对于后续子组件，剩余绘制范围会按 [SliverGeometry.layoutExtent] 更新。
- `mainAxisExtent` 是传给每个子组件的 [SliverConstraints.viewportMainAxisExtent]。
- `crossAxisExtent` 是传给每个子组件的 [SliverConstraints.crossAxisExtent]。
- `growthDirection` 是传给每个子组件的 [SliverConstraints.growthDirection]。

返回遇到的第一个非零的 [SliverGeometry.scrollOffsetCorrection]（如果有）。否则返回 0.0。典型的调用方会反复调用此函数，直到返回 0.0。

### maxScrollObstructionExtentBefore

```dart
double maxScrollObstructionExtentBefore(RenderSliver child)
```

返回视口内 [child] 之前所有 Sliver 的总滚动遮挡范围。

这是内容实际可滚动区域被缩减的范围。举例来说，一个固定在顶部的应用栏会将内容实际可滚动的区域缩减该应用栏的高度。

### paintOffsetOf

```dart
Offset paintOffsetOf(RenderSliver child)
```

给定 `child` 应被绘制的偏移量。

返回的偏移量是从视口内部的左上角到 `child` 绘制坐标系左上角的偏移。

另请参阅：

- [computeAbsolutePaintOffset]，通过显式的布局偏移量和生长方向来计算绘制偏移量，而不是使用布局期间为子组件计算出的值。

### scrollOffsetOf

```dart
double scrollOffsetOf(
  RenderSliver child,
  double scrollOffsetWithinChild,
)
```

返回给定 `child` 内、给定 `scrollOffsetWithinChild` 对应的视口内滚动偏移量。

返回值是一个估计值，假定视口内的各 Sliver 在其滚动偏移量变化时不会改变布局范围。

### updateChildLayoutOffset

```dart
void updateChildLayoutOffset(
  RenderSliver child,
  double layoutOffset,
  GrowthDirection growthDirection,
)
```

在 [layoutChildSequence] 期间调用，用于存储给定子组件的布局偏移量。

不同子类会为其子组件的布局偏移量使用不同的表示方式（例如逻辑坐标或物理坐标）。此函数让子类可以在将子组件的布局偏移量存入其父数据之前先进行转换。

### updateOutOfBandData

```dart
void updateOutOfBandData(
  GrowthDirection growthDirection,
  SliverGeometry childLayoutGeometry,
)
```

在 [layoutChildSequence] 期间为每个子组件调用。

通常被子类用于更新带外数据，例如每个子组件对应的最大滚动范围。
