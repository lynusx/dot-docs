---
title: TwoDimensionalScrollView
slug: TwoDimensionalScrollView-class
---

一个结合了 [TwoDimensionalScrollable] 和 [TwoDimensionalViewport] 的组件，用于创建一个可在垂直和水平两个方向上交互滚动的内容窗格。

一个双向可滚动组件由三部分组成：

1. 一个 [TwoDimensionalScrollable] 组件，负责监听各种用户手势，并实现滚动的交互设计。2. 一个 [TwoDimensionalViewport] 组件，通过只显示滚动视图内部分组件的方式，实现滚动的视觉设计。3. 一个 [TwoDimensionalChildDelegate]，提供滚动视图中可见的子组件。

[TwoDimensionalScrollView] 通过创建 [TwoDimensionalScrollable]，并把 [buildViewport] 的实现交由其子类完成（该方法会构建一个 [TwoDimensionalViewport] 的子类），来协调这些组成部分。[TwoDimensionalChildDelegate] 由 [delegate] 参数提供。

一个 [TwoDimensionalScrollView] 拥有两个不同的 [ScrollPosition]，每个 [Axis] 一个。这也意味着这两个位置各自对应一个独立的 [ScrollController]。要获取用于访问 ScrollPosition 的 ScrollController，可使用传给该滚动视图的对应轴的 [ScrollableDetails.controller] 属性。

## 构造函数

### new

```dart
const TwoDimensionalScrollView({
  Key? key,
  bool? primary,
  Axis mainAxis = Axis.vertical,
  ScrollableDetails verticalDetails = const ScrollableDetails.vertical(),
  ScrollableDetails horizontalDetails = const ScrollableDetails.horizontal(),
  required TwoDimensionalChildDelegate delegate,
  double? cacheExtent,
  CacheExtentStyle? cacheExtentStyle,
  ScrollCacheExtent? scrollCacheExtent,
  DiagonalDragBehavior diagonalDragBehavior = DiagonalDragBehavior.none,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  ScrollViewKeyboardDismissBehavior? keyboardDismissBehavior,
  Clip clipBehavior = Clip.hardEdge,
  HitTestBehavior hitTestBehavior = HitTestBehavior.opaque,
})
```

创建一个可在两个方向上滚动的组件。

[primary] 参数与 [mainAxis] 相关联。如果为主轴配置了 [primary]，则该主轴的 [ScrollableDetails.controller] 必须为 null。如果 [primary] 为 true，则会将该组件周围最近的 [PrimaryScrollController] 附加到该轴的滚动位置上。

## 实例属性

### cacheExtent

{@macro flutter.rendering.RenderViewportBase.cacheExtent}

### cacheExtentStyle

{@macro flutter.rendering.RenderViewportBase.cacheExtentStyle}

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认为 [Clip.hardEdge]。

### delegate

一个为 [TwoDimensionalScrollView] 提供子组件的 delegate。

### diagonalDragBehavior

滚动手势应锁定在单一轴向上、允许在两个轴向上自由移动，还是按加权比例评估。

默认为 [DiagonalDragBehavior.none]，即锁定轴向，一次只接收一个方向的输入。

### dragStartBehavior

{@macro flutter.widgets.scrollable.dragStartBehavior}

### hitTestBehavior

{@macro flutter.widgets.scrollable.hitTestBehavior}

该值对两个轴向均适用。

### horizontalDetails

水平方向 Scrollable 的配置。

可以通过这些 [ScrollableDetails] 为水平轴设置 [AxisDirection]、[ScrollController]、[ScrollPhysics] 等。

### keyboardDismissBehavior

{@macro flutter.widgets.scroll_view.keyboardDismissBehavior}

如果 [keyboardDismissBehavior] 为 null，则会回退使用继承的 [ScrollBehavior.getKeyboardDismissBehavior]。

### mainAxis

两个轴中的主轴。

用于决定 [primary] 为 true 时应如何应用。

该值也应提供给 [TwoDimensionalViewport] 的子类，用于确定子组件的绘制顺序。

### primary

{@macro flutter.widgets.scroll_view.primary}

### scrollCacheExtent

{@macro flutter.rendering.RenderViewportBase.scrollCacheExtent}

### verticalDetails

垂直方向 Scrollable 的配置。

可以通过这些 [ScrollableDetails] 为垂直轴设置 [AxisDirection]、[ScrollController]、[ScrollPhysics] 等。

## 实例方法

### buildViewport

```dart
Widget buildViewport(
  BuildContext context,
  ViewportOffset verticalOffset,
  ViewportOffset horizontalOffset,
)
```

构建这个二维视口（viewport）。

子类可以重写此方法以改变视口的构建方式，通常会构建 [TwoDimensionalViewport] 的一个子类。

`verticalOffset` 和 `horizontalOffset` 参数的值来自 [TwoDimensionalScrollable.viewportBuilder]。
