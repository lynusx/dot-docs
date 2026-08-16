---
title: TwoDimensionalScrollable
slug: TwoDimensionalScrollable-class
---

一个同时管理垂直和水平方向滚动，并通知呈现其内容所依赖的 [TwoDimensionalViewport] 的组件。

[TwoDimensionalScrollable] 在垂直和水平两个轴上实现了可滚动组件的交互模型，包括手势识别，但不关心实际显示子组件的 [TwoDimensionalViewport] 是如何构建的。

直接构造 [TwoDimensionalScrollable] 的情况比较少见。通常应考虑继承 [TwoDimensionalScrollView]，它把两个方向上的滚动、viewport 呈现和布局模型结合在了一起。

另请参阅：

- [TwoDimensionalScrollView]，一个用于在两个方向上显示可滚动子组件数组的抽象基类。
- [TwoDimensionalViewport]，可用于自定义子组件布局模型。

## 构造函数

### new

```dart
const TwoDimensionalScrollable({
  Key? key,
  required ScrollableDetails horizontalDetails,
  required ScrollableDetails verticalDetails,
  required TwoDimensionalViewportBuilder viewportBuilder,
  ScrollIncrementCalculator? incrementCalculator,
  String? restorationId,
  bool excludeFromSemantics = false,
  DiagonalDragBehavior diagonalDragBehavior = DiagonalDragBehavior.none,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  HitTestBehavior hitTestBehavior = HitTestBehavior.opaque,
})
```

创建一个在两个维度上滚动的组件。

[horizontalDetails]、[verticalDetails] 和 [viewportBuilder] 都不能为 null。

## 静态方法

### maybeOf

```dart
TwoDimensionalScrollableState? maybeOf(BuildContext context)
```

返回包含给定上下文的最近一个此类实例的 state；如果找不到，则返回 null。

典型用法如下：

```dart
TwoDimensionalScrollableState? scrollable = TwoDimensionalScrollable.maybeOf(context);
```

调用此方法会对 [context] 中最近的 [TwoDimensionalScrollable] 建立依赖关系。内部的 [Scrollable] 可以通过 [TwoDimensionalScrollableState.verticalScrollable] 和 [TwoDimensionalScrollableState.horizontalScrollable] 访问。

另外，也可以通过为 `axis` 参数提供所需的 [Axis] 来使用 [Scrollable.maybeOf]。

另请参阅：

- [TwoDimensionalScrollable.of]，与此方法类似，但如果找不到 [Scrollable] 祖先节点则会触发断言。

### of

```dart
TwoDimensionalScrollableState of(BuildContext context)
```

返回包含给定上下文的最近一个此类实例的 state。

典型用法如下：

```dart
TwoDimensionalScrollableState scrollable = TwoDimensionalScrollable.of(context);
```

调用此方法会对 [context] 中最近的 [TwoDimensionalScrollable] 建立依赖关系。内部的 [Scrollable] 可以通过 [TwoDimensionalScrollableState.verticalScrollable] 和 [TwoDimensionalScrollableState.horizontalScrollable] 访问。

如果找不到 [TwoDimensionalScrollable] 祖先节点，该方法会在调试模式下触发断言，并在发布模式下抛出异常。

另外，也可以通过为 `axis` 参数提供所需的 [Axis] 来使用 [Scrollable.of]。

另请参阅：

- [TwoDimensionalScrollable.maybeOf]，与此方法类似，但如果找不到 [TwoDimensionalScrollable] 祖先节点则返回 null。

## 实例属性

### diagonalDragBehavior

滚动手势应如何锁定到某一个轴，或者允许在两个轴上自由移动。

### dragStartBehavior

{@macro flutter.widgets.scrollable.dragStartBehavior}

该值同时应用于两个轴。

### excludeFromSemantics

{@macro flutter.widgets.scrollable.excludeFromSemantics}

该值同时应用于两个轴。

### hitTestBehavior

{@macro flutter.widgets.scrollable.hitTestBehavior}

该值同时应用于两个轴。

### horizontalDetails

水平方向 [Scrollable] 的配置。

这些 [ScrollableDetails] 可用于设置水平轴的 [AxisDirection]、[ScrollController]、[ScrollPhysics] 等。

### incrementCalculator

{@macro flutter.widgets.Scrollable.incrementCalculator}

该值同时应用于两个轴。

### restorationId

{@macro flutter.widgets.scrollable.restorationId}

在内部，[TwoDimensionalScrollable] 会引入一个 [RestorationScope]，并为其赋予该值。其中的两个 [Scrollable] 随后会在该作用域内获得各自唯一的 ID。

### verticalDetails

垂直方向 [Scrollable] 的配置。

这些 [ScrollableDetails] 可用于设置垂直轴的 [AxisDirection]、[ScrollController]、[ScrollPhysics] 等。

### viewportBuilder

构建用于显示可滚动内容的 viewport。

[TwoDimensionalViewport] 会使用给定的两个 [ViewportOffset] 来确定其内容中实际通过 viewport 可见的部分。

另请参阅：

- [TwoDimensionalViewport]，一种在两个维度上显示一系列组件的 viewport。
