---
title: RenderSliver
slug: RenderSliver-class
---

在视口中实现滚动效果的渲染对象的基类。

[RenderViewport] 持有一个子 sliver 列表。每个 sliver ——字面意思是视口内容的一个切片——依次进行布局，在此过程中覆盖整个视口。（每个 sliver 每次都会进行布局，即便是那些因为已"滚出视口"或位于视口末端之外而尺寸为零的 sliver。）

sliver 遵循 _sliver 协议_：在 [layout] 期间，每个 sliver 会接收一个 [SliverConstraints] 对象，并计算出相应的 [SliverGeometry]，描述它在视口中的位置。这与 [RenderBox] 使用的 box 协议类似：后者以 [BoxConstraints] 作为输入，计算出一个 [Size]。

sliver 有一个前导边缘（leading edge），即该 sliver 的 [SliverConstraints.scrollOffset] 所描述的位置的起点。sliver 有若干维度，其中最主要的是 [SliverGeometry.paintExtent]，它描述该 sliver 沿主轴方向的范围，从前导边缘开始，到达视口末端或 sliver 末端（以先到者为准）为止。

sliver 可以根据不断变化的约束，以非线性的方式改变自身尺寸，以实现各种滚动效果。例如，[SliverAppBar] 所依赖的各种 [RenderSliverPersistentHeader] 子类，可以实现"无论滚动偏移量如何变化都保持可见"，或者"根据用户滚动方向（[SliverConstraints.userScrollDirection]）在不同偏移量处重新出现"等效果。

{@youtube 560 315 https://www.youtube.com/watch?v=Mz3kHQxBjGg}

## 编写 RenderSliver 子类

sliver 可以拥有 sliver 类型的子级，也可以拥有来自另一坐标系统的子级，通常是 box 类型的子级。（关于 box 协议的详细信息，参见 [RenderBox]。）sliver 也可以有不同的子级模型，通常是拥有单个子级，或拥有一个子级列表。

### sliver 示例

一个拥有单个子级、且该子级本身也是 sliver 的典型例子是 [RenderSliverPadding]，它对其子级施加缩进。像这样的 sliver 到 sliver 的渲染对象，必须为其子级构造一个 [SliverConstraints] 对象，然后获取子级的 [SliverGeometry]，并用它来构成自身的 [geometry]。

另一种常见的单子级 sliver，是拥有单个 [RenderBox] 子级的 sliver。[RenderSliverToBoxAdapter] 就是一个例子，它布局单个 box 并让自身尺寸围绕该 box。这种 sliver 必须使用其 [SliverConstraints] 为子级创建一个 [BoxConstraints]，对子级进行布局（使用子级的 [layout] 方法），然后使用子级的 [RenderBox.size] 生成该 sliver 的 [SliverGeometry]。

不过最常见的 sliver 是拥有多个子级的 sliver。最直观的例子是 [RenderSliverList]，它沿主轴方向依次排列其子级。与单 box 子级的 sliver 情况类似，它使用自身的 [constraints] 为子级创建 [BoxConstraints]，然后使用来自所有子级的汇总信息生成自身的 [geometry]。但与单子级情况不同的是，它会审慎选择实际要布局（以及之后要绘制）的子级。如果滚动偏移量是 1000 像素，且此前已确定前三个子级各自高 400 像素，那么它会跳过前两个子级，从第三个子级开始布局。

### 布局

在布局过程中，sliver 需要确定自身的 [geometry]，其中包括它的尺寸（[SliverGeometry.paintExtent]）以及下一个 sliver 的位置（[SliverGeometry.layoutExtent]），还包括其每个子级的位置——这些都基于视口传入的 [constraints]，例如滚动偏移量（[SliverConstraints.scrollOffset]）。

例如，一个只绘制高 100 像素的 box 的 sliver，在滚动偏移量为零时会将其 [SliverGeometry.paintExtent] 报告为 100 像素；当滚动偏移量为 75 像素时，会将其 [SliverGeometry.paintExtent] 报告为 25 像素；当滚动偏移量达到或超过 100 像素时，会报告为零。（这里假设 [SliverConstraints.remainingPaintExtent] 大于 100 像素。）

作为该系统输入的各种维度都包含在 [constraints] 中，详细说明参见 [SliverConstraints] 类的文档。

[performLayout] 函数必须接收这些 [constraints]，并创建一个 [SliverGeometry] 对象，然后将其赋值给 [geometry] 属性。geometry 中可配置的各个维度，详细说明参见 [SliverGeometry] 类的文档。

### 绘制

除了实现布局，sliver 还必须实现绘制，具体做法是重写 [paint] 方法。

调用 [paint] 方法时会传入一个 [Offset]，表示从 [Canvas] 原点到该 sliver 左上角的偏移量，_无论轴方向如何_。

子类还应重写 [applyPaintTransform]，以提供描述每个子级相对于该 sliver 位置的 [Matrix4]。（这个方法在无障碍功能层等场景中用于确定子级的边界。）

### 命中测试

要实现命中测试，可以重写 [hitTestSelf] 和 [hitTestChildren] 方法；对于更复杂的情况，也可以直接重写 [hitTest] 方法。

要真正响应指针事件，可以实现 [handleEvent] 方法。默认情况下它什么都不做。（通常手势是由 box 协议中的组件处理的，而不是直接由 sliver 处理。）

### 辅助方法

sliver 应当实现若干方法，这些方法能让其他方法的实现更容易。下面列出的每个方法都有详细文档。此外，可以混入 [RenderSliverHelpers] 类来使用一些有用的方法。

#### childScrollOffset

如果子类将子级定位在滚动偏移量为零以外的位置，则应重写 [childScrollOffset]。例如，[RenderSliverList] 和 [RenderSliverGrid] 重写了此方法，而 [RenderSliverToBoxAdapter] 没有。

[Scrollable.ensureVisible] 等场景会用到此方法。

#### childMainAxisPosition

子类应实现 [childMainAxisPosition]，以描述其子级的位置。

#### childCrossAxisPosition

如果子类将子级定位在交叉轴上非零的位置，则应重写 [childCrossAxisPosition]。例如 [RenderSliverGrid] 就重写了此方法。

## 实例属性

### centerOffsetAdjustment

no setter
对于居中 sliver 而言，指该 sliver 在绝对零滚动偏移量之前所能覆盖的距离。

例如，如果一个 [AxisDirection.down] 方向、[RenderViewport.anchor] 为 0.5 的视口中有一个高度为 100.0 的单个 sliver，且它的 [centerOffsetAdjustment] 返回 50.0，那么当滚动偏移量为 0.0 时，该 sliver 会在视口中居中显示。

这里的距离方向与 [RenderViewport.axisDirection] 相反，因此该值通常为正。

### ensureSemantics

no setter
此 sliver 是否应包含在语义树中。

[RenderViewportBase] 使用此值来确保某个 sliver 无论其 geometry 如何都会被包含在语义树中。

[RenderSliver] 应将此值重写为 `true`，以确保其子级被包含在语义树中。例如，如果你的 sliver 位于某个 [RenderViewport] 之下，你可能想用 [SliverEnsureSemantics] 包装它，以确保：

1. 无论其 geometry 如何，它仍会被 [RenderViewportBase.visitChildrenForSemantics] 访问到，即使该 sliver 处于当前视口和缓存范围之外。2. 它的语义信息不会被 [RenderViewport] 在 [RenderViewportBase.describeSemanticsClip] 或 [RenderViewportBase.describeApproximatePaintClip] 中裁剪掉。

如果某个 [RenderSliver] 没有提供有效的 [semanticBounds]，它仍会从语义树中被剔除。

默认为 `false`。

### geometry

no setter
此 sliver 占用的空间量。

当该对象被标记为需要布局时，此值处于过期状态。在 [performLayout] 期间，除非调用子级的 [layout] 函数时将 parentUsesSize 传为 true，否则不要读取子级的 [geometry]。

sliver 的 geometry 只应在该 sliver 的 [performLayout] 或 [performResize] 函数中设置。如果你想在这些函数之外修改某个 sliver 的 geometry，应改为调用 [markNeedsLayout] 来安排该 sliver 的布局。

## 实例方法

### calculateCacheOffset

```dart
double calculateCacheOffset(
  SliverConstraints constraints, {
  required double from,
  required double to,
})
```

计算从 `from` 到 `to` 这段区域中，位于视口缓存范围内的部分。这里假设只有从 [SliverConstraints.cacheOrigin] 开始、高度为 [SliverConstraints.remainingCacheExtent] 的区域是可见的，且滚动偏移量与绘制偏移量之间是线性关系。

如果已消耗的滚动偏移量与已消耗的缓存范围之间不存在 1:1 的关系，此方法就没有意义。

### calculatePaintOffset

```dart
double calculatePaintOffset(
  SliverConstraints constraints, {
  required double from,
  required double to,
})
```

计算从 `from` 到 `to` 这段区域中可见的部分。这里假设只有从 [SliverConstraints.scrollOffset] 开始、高度为 [SliverConstraints.remainingPaintExtent] 的区域是可见的，且滚动偏移量与绘制偏移量之间是线性关系。

例如，如果约束中滚动偏移量为 100、剩余绘制范围为 100，而传给此方法的参数描述的是 50..150 这段区域，那么返回值将是 50（从滚动偏移量 100 到滚动偏移量 150）。

如果已消耗的滚动偏移量与已消耗的绘制范围之间不存在 1:1 的关系，此方法就没有意义。例如，如果该 sliver 每次绘制的量始终相同，但消耗的滚动偏移量范围却与 [SliverConstraints.scrollOffset] 成正比，那么这个函数的结果就不会一致。

### childCrossAxisPosition

```dart
double childCrossAxisPosition(covariant RenderObject child)
```

返回从该 sliver 的 [paint] 坐标系中交叉轴零点，到给定子级最近一侧之间沿交叉轴方向的距离。

例如，如果 [constraints] 描述该 sliver 的轴方向为 [AxisDirection.down]，那么这就是从该 sliver 左侧到子级左侧的距离。同样，如果 [constraints] 描述该 sliver 的轴方向为 [AxisDirection.up]，这个值也是相同的。如果轴方向是 [AxisDirection.left] 或 [AxisDirection.right]，那么这就是从该 sliver 顶部到子级顶部的距离。

对不可见的子级调用此方法是无效的。

### childMainAxisPosition

```dart
double childMainAxisPosition(covariant RenderObject child)
```

返回从该 sliver _可见_ 的前导边缘，到给定子级最靠近该边缘一侧的距离。

例如，如果 [constraints] 描述该 sliver 的轴方向为 [AxisDirection.down]，那么这就是从该 sliver 可见部分的顶部到子级顶部的距离。反之，如果 [constraints] 描述该 sliver 的轴方向为 [AxisDirection.up]，那么这就是从该 sliver 可见部分的底部到子级底部的距离。在这两种情况下，这个方向都是 [SliverConstraints.scrollOffset] 和 [SliverLogicalParentData.layoutOffset] 增大的方向。

对于 [RenderSliver] 类型的子级，其前导边缘是该 _子级_ 可见部分的前导边缘，而不是该子级本地坐标系中滚动偏移量为 0.0 的那部分。对于非 [RenderSliver] 类型的子级，例如 [RenderBox] 子级，则是到该 box 边缘的实际距离，因为这些 box 不知道如何处理被滚动的情况。

此方法与 [childScrollOffset] 的区别在于：[childMainAxisPosition] 给出的是从该 sliver _可见_ 前导边缘起算的距离，而 [childScrollOffset] 给出的是从该 sliver 零滚动偏移量起算的距离。

对不可见的子级调用此方法是无效的。

### childScrollOffset

```dart
double? childScrollOffset(covariant RenderObject child)
```

返回给定子级前导边缘所对应的滚动偏移量。

`child` 必须是该 sliver 的子级。

如果 [child] 之前存在被固定（pinned）的 sliver，则该偏移量应减去这些被固定子级的范围。这种情况可能出现在拥有多个 sliver 子级的 [RenderSliver] 中，例如 [RenderSliverMainAxisGroup]。

此方法与 [childMainAxisPosition] 的区别在于：[childMainAxisPosition] 给出的是从该 sliver _可见_ 前导边缘起算的距离，而 [childScrollOffset] 给出的是从该 sliver 零滚动偏移量起算的距离。

### getAbsoluteSize

```dart
Size getAbsoluteSize()
```

返回该 sliver 的绝对 [Size]。

各维度值始终为正，且只有在 [layout] 完成之后调用此方法才有效。

另请参阅：

- [getAbsoluteSizeRelativeToOrigin]，返回相对于该 sliver 前导边缘的尺寸。

### getAbsoluteSizeRelativeToOrigin

```dart
Size getAbsoluteSizeRelativeToOrigin()
```

返回一个 [Size]，其维度是相对于该 sliver 前导边缘计算的，具体来说与传给 [paint] 方法的偏移量相同。这意味着这些维度值可能为负。

只有在 [layout] 完成之后调用此方法才有效。

另请参阅：

- [getAbsoluteSize]，返回绝对尺寸。

### getMaxPaintRect

```dart
Rect getMaxPaintRect()
```

返回覆盖该 sliver 全部绘制范围的 [Rect]。

[Rect] 用该 [RenderSliver] 的本地坐标系表示，该坐标系与 [PaintingContext] 画布的轴对齐。坐标系的原点 (0,0) 对应传给 [paint] 方法的 `offset` 参数。

### hitTest

```dart
bool hitTest(
  SliverHitTestResult result, {
  required double mainAxisPosition,
  required double crossAxisPosition,
})
```

确定位于给定位置的一组渲染对象。

如果给定的点位于此渲染对象或其某个后代内部，则返回 true。将所有包含该点的渲染对象添加到给定的命中测试结果中。

调用方负责以被调用方的本地坐标系提供位置信息；被调用方负责检查给定位置是否位于其边界内。

命中测试要求布局是最新的，但不要求绘制是最新的。也就是说，渲染对象在 [hitTest] 中可以依赖 [performLayout] 已被调用，但不能依赖 [paint] 已被调用。例如，某个渲染对象可能是 [RenderOpacity] 对象的子级，而后者在其透明度为零时，即使不 [paint] 其子级，也会对子级调用 [hitTest]。

## RenderSliver 对象的坐标系

`mainAxisPosition` 是沿 [AxisDirection]（应用 [GrowthDirection] 之后）方向、从该 sliver 已绘制区域边缘算起的距离。这个方向可能不太符合直觉，例如在 [AxisDirection.up] 的情况下，这是从该 sliver 已绘制区域 _底部_ 算起的距离。

`crossAxisPosition` 是另一根轴方向上的距离。如果交叉轴是水平方向（即 [SliverConstraints.axisDirection] 为 [AxisDirection.down] 或 [AxisDirection.up]），那么 `crossAxisPosition` 是从该 sliver 左边缘算起的距离。如果交叉轴是垂直方向（即 [SliverConstraints.axisDirection] 为 [AxisDirection.right] 或 [AxisDirection.left]），那么 `crossAxisPosition` 是从该 sliver 顶边缘算起的距离。

## 为 sliver 实现命中测试

为新的 sliver 渲染对象实现命中测试，最直接的方式是重写其 [hitTestSelf] 和 [hitTestChildren] 方法。

### hitTestChildren

```dart
bool hitTestChildren(
  SliverHitTestResult result, {
  required double mainAxisPosition,
  required double crossAxisPosition,
})
```

重写此方法，检查是否有子级位于给定位置。

通常应按绘制顺序的逆序对子级进行命中测试，这样在子级重叠的位置进行命中测试时，会命中视觉上"位于最上层"（即后绘制）的子级。

由 [hitTest] 使用。如果你重写了 [hitTest] 且不调用此函数，则不需要实现此函数。

关于参数语义的讨论，参见 [hitTest]。

### hitTestSelf

```dart
bool hitTestSelf({
  required double mainAxisPosition,
  required double crossAxisPosition,
})
```

如果此渲染对象即使其子级未被命中也可能被命中，则重写此方法。

由 [hitTest] 使用。如果你重写了 [hitTest] 且不调用此函数，则不需要实现此函数。

关于参数语义的讨论，参见 [hitTest]。
