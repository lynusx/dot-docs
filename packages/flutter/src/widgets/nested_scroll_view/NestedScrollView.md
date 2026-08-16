---
title: NestedScrollView
slug: NestedScrollView-class
---

一个可滚动视图，其内部可以嵌套其他可滚动视图，且它们的滚动位置在本质上相互关联。

该组件最常见的用法，是一个可滚动视图，其头部（由 [headerSliverBuilder] 构建）包含一个带有 [TabBar] 的可伸缩 [SliverAppBar]，而 [body] 中包含一个 [TabBarView]，从而使可滚动视图的内容随当前可见的标签页而变化。

## 设计动机

在普通的 [ScrollView] 中，只有一组 sliver（可滚动视图的组成部分）。如果其中某个 sliver 承载了一个反方向滚动的 [TabBarView]（例如，允许用户在各标签页对应的页面之间水平滑动，而列表本身垂直滚动），那么该 [TabBarView] 内部的任何列表都不会与外层的 [ScrollView] 产生交互。例如，快速滑动内层列表使其滚动到顶部，并不会使外层 [ScrollView] 中已折叠的 [SliverAppBar] 展开。

[NestedScrollView] 通过为外层 [ScrollView] 和内层 [ScrollView]（[TabBarView] 内部的那些）提供自定义的 [ScrollController] 来解决这个问题，把它们联结在一起，使其在用户看来就像是一个统一连贯的可滚动视图。

{@tool dartpad}
该示例展示了一个 [NestedScrollView]：其头部是 [SliverAppBar] 中的 [TabBar] 与其他内容的组合，其 body 则是一个 [TabBarView]。它使用了一对 [SliverOverlapAbsorber]/[SliverOverlapInjector] 来使内层列表正确对齐，并使用了 [SafeArea] 来避免任何水平方向上的干扰（例如手机横放时 iOS 上的"刘海"）。此外，还使用了 [PageStorageKey] 来记住每个标签页列表的滚动位置。

** 参见 examples/api/lib/widgets/nested_scroll_view/nested_scroll_view.0.dart 中的代码 **
{@end-tool}

## 在 [NestedScrollView] 中使用 [SliverAppBar]

在 [NestedScrollView] 的外层滚动视图（即 [headerSliverBuilder]）中使用 [SliverAppBar] 时，可能需要一些特殊配置，才能使其表现得如同外层和内层是同一个滚动视图（例如 [CustomScrollView]）时一样。

### 固定（pinned）的 [SliverAppBar]

固定（pinned）的 [SliverAppBar] 在 [NestedScrollView] 中的表现，与其在其他滚动视图（如 [CustomScrollView]）中的表现完全一致。使用 [SliverAppBar.pinned] 时，应用栏会始终显示在滚动视图的顶部。应用栏仍然可以随用户滚动而展开和收缩，但它会一直保持可见，而不会被滚出视图之外。

这在 [NestedScrollView] 中是自然生效的，因为固定的 [SliverAppBar] 本就不应随视口的可见部分移入或移出。无论内层还是外层的 [Scrollable] 发生移动，应用栏都会如预期般持续保持可见。

如果应用栏同时具备浮动（floating）、固定（pinned），并使用了展开高度，请遵循下文所述的浮动约定。

### 浮动（floating）的 [SliverAppBar]

当把使用 [SliverAppBar.floating] 的浮动 [SliverAppBar] 放置在外层可滚动视图或 [headerSliverBuilder] 中时，它不会自动被触发浮动到内层滚动视图（即 [body]）之上。

这是因为浮动应用栏是依据其自身所在 [Scrollable] 的滚动偏移量来决定浮动行为的。由于内层和外层是两个独立的 [Scrollable]，外层头部中的 [SliverAppBar] 无法感知内层 body 滚动偏移量的变化。

要让外层浮动，请使用 [NestedScrollView.floatHeaderSlivers]。设为 true 时，嵌套滚动协调器会优先让头部的 sliver 浮动，然后再将剩余的拖动量应用到 body 上。

此外，当应用栏同时具备浮动、固定，并使用了展开高度时，也应该使用 `floatHeaderSlivers` 标志。在这种配置下，应用栏的伸缩区域会展开和折叠，而应用栏的主要部分则始终保持固定。

{@tool dartpad}
该简单示例展示了一个头部包含浮动 [SliverAppBar] 的 [NestedScrollView]。通过使用 [floatHeaderSlivers] 属性，外层与内层 [Scrollable] 之间的浮动行为得到了协调，因此其表现如同处于同一个可滚动视图中一样。

** 参见 examples/api/lib/widgets/nested_scroll_view/nested_scroll_view.1.dart 中的代码 **
{@end-tool}

### 吸附（snapping）的 [SliverAppBar]

浮动的 [SliverAppBar] 还可以选择执行吸附动画。如果 [SliverAppBar.snap] 为 true，那么一次会露出浮动应用栏的滚动会触发一个动画，将整个应用栏滑入视图。类似地，如果一次滚动会隐藏应用栏，动画则会将应用栏完全滑出视图。

在 [NestedScrollView] 中，可以只执行吸附动画而不让应用栏浮入浮出。只要不使用 [NestedScrollView.floatHeaderSlivers]，应用栏就会以吸附方式滑入滑出，而不会浮动。

在 [NestedScrollView] 中实现时，[SliverAppBar.snap] 动画应与 [SliverOverlapAbsorber] 及 [SliverOverlapInjector] 组件配合使用。这些组件会捕获头部中 [SliverAppBar] 的任何重叠行为，并将其重定向到 body 中的 [SliverOverlapInjector]。如果缺少它们，即便内层滚动视图自认为尚未被滚动，下方嵌套的"内层"滚动视图也有可能最终被 [SliverAppBar] 遮挡。

{@tool dartpad}
该简单示例展示了一个头部包含吸附式浮动 [SliverAppBar] 的 [NestedScrollView]。在 _不_ 设置任何额外标志（例如 [NestedScrollView.floatHeaderSlivers]）的情况下，[SliverAppBar] 会以动画方式滑入滑出，而不会浮动。[SliverOverlapAbsorber] 与 [SliverOverlapInjector] 则维持了两个独立滚动视图之间的正确对齐。

** 参见 examples/api/lib/widgets/nested_scroll_view/nested_scroll_view.2.dart 中的代码 **
{@end-tool}

### 同时吸附与浮动的 [SliverAppBar]

目前，[NestedScrollView] 不支持外层可滚动视图同时进行浮动和吸附，例如同时使用 [SliverAppBar.floating] 和 [SliverAppBar.snap]。

### 拉伸（stretching）的 [SliverAppBar]

目前，[NestedScrollView] 不支持外层可滚动视图的拉伸效果，例如使用 [SliverAppBar.stretch]。

另请参阅：

- [SliverAppBar]：其中有浮动、固定、吸附等不同配置的示例。
- [SliverOverlapAbsorber]：包裹另一个 sliver 的 sliver，会强制将其布局范围视为重叠部分。
- [SliverOverlapInjector]：一个依据存储在 [SliverOverlapAbsorberHandle] 中的值来确定自身 sliver 几何信息的 sliver。

## 构造函数

### new

```dart
const NestedScrollView({
  Key? key,
  ScrollController? controller,
  Axis scrollDirection = Axis.vertical,
  bool reverse = false,
  ScrollPhysics? physics,
  required NestedScrollViewHeaderSliversBuilder headerSliverBuilder,
  required Widget body,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  bool floatHeaderSlivers = false,
  Clip clipBehavior = Clip.hardEdge,
  HitTestBehavior hitTestBehavior = HitTestBehavior.opaque,
  String? restorationId,
  ScrollBehavior? scrollBehavior,
})
```

创建一个嵌套滚动视图。

[reverse]、[headerSliverBuilder] 和 [body] 参数不能为 null。

## 静态方法

### sliverOverlapAbsorberHandleFor

```dart
SliverOverlapAbsorberHandle sliverOverlapAbsorberHandleFor(
  BuildContext context,
)
```

返回最近的祖先 [NestedScrollView] 的 [SliverOverlapAbsorberHandle]。

配置 [SliverOverlapAbsorber] 和 [SliverOverlapInjector] 组件时需要用到它。

关于如何使用该方法的示例代码，参见 [NestedScrollView] 文档。

## 实例属性

### body

在 [NestedScrollView] 内部显示的组件。

通常这里会是 [TabBarView]。

[body] 是在提供了 [PrimaryScrollController] 的上下文中构建的，该控制器会与 [NestedScrollView] 的滚动控制器交互。因此，[body] 内部任何打算随 [NestedScrollView] 一起滚动的 [ListView] 或其他基于 [Scrollable] 的组件，都不应显式指定 [ScrollController]，而应让其默认使用 [NestedScrollView] 提供的 [PrimaryScrollController]。

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认为 [Clip.hardEdge]。

### controller

可用于控制外层滚动视图滚动位置的对象。

### dragStartBehavior

{@macro flutter.widgets.scrollable.dragStartBehavior}

### floatHeaderSlivers

在向回滚动时，[NestedScrollView] 的协调器是否应优先处理外层可滚动视图而非内层。

这对于外层可滚动视图中包含一个预期会浮动的 [SliverAppBar] 的场景很有用。

### headerSliverBuilder

用于构建位于内层滚动视图（即 [body] 给出的内容）之前的各组件的 builder。

通常用它来创建带有 [TabBar] 的 [SliverAppBar]。

### hitTestBehavior

{@macro flutter.widgets.scrollable.hitTestBehavior}

默认为 [HitTestBehavior.opaque]。

### physics

该滚动视图应如何响应用户输入。

例如，它决定了用户停止拖动滚动视图后该视图会如何继续动画滚动（通过提供 [ScrollPhysics.createBallisticSimulation] 的自定义实现，可以覆盖物理行为的这一特定方面）。

如果为 [scrollBehavior] 提供了显式的 [ScrollBehavior]，则该行为所提供的 [ScrollPhysics] 优先级会高于 [physics]。

默认与平台惯例保持一致。

所提供对象的 [ScrollPhysics.applyBoundaryConditions] 实现不应允许滚动超出由传入该方法的 [ScrollMetrics.minScrollExtent] 和 [ScrollMetrics.maxScrollExtent] 属性所描述的滚动范围。如果不满足这一不变量，嵌套滚动视图对用户滚动的响应可能会出现异常。

该属性仅适用于由 [headerSliverBuilder] 返回的各 sliver 组成的外层滚动视图，因为内层滚动视图并非由 [NestedScrollView] 直接配置。若希望内外两者使用相同的 [ScrollPhysics] 滚动，需要以同样的方式配置 [body] 的滚动视图；或者在祖先节点使用一个 [ScrollBehavior]，让内外两个滚动视图都继承相同的 [ScrollPhysics]。这使得 NestedScrollView 可以有灵活的配置方式。

[ScrollPhysics] 还决定了 [NestedScrollView] 是否能接受用户输入来改变滚动偏移量。例如，[NeverScrollableScrollPhysics] 通常不允许用户拖动滚动视图，但在这种情况下，只要两个滚动视图中有一个可以被拖动，拖动就会被允许。若要禁止拖动，需要将两个滚动视图都配置为 [NeverScrollableScrollPhysics]。

### restorationId

{@macro flutter.widgets.scrollable.restorationId}

### reverse

该滚动视图是否沿阅读方向滚动。

例如，如果阅读方向为从左到右，且 [scrollDirection] 为 [Axis.horizontal]，那么当 [reverse] 为 false 时滚动视图从左向右滚动，为 true 时则从右向左滚动。

类似地，如果 [scrollDirection] 为 [Axis.vertical]，那么当 [reverse] 为 false 时滚动视图从上向下滚动，为 true 时则从下向上滚动。

该属性仅适用于由 [headerSliverBuilder] 返回的各 sliver 组成的外层滚动视图，因为内层滚动视图并非由 [NestedScrollView] 直接配置。若希望两者的滚动方向一致，需要以同样的方式配置 [body] 的滚动视图。这使得 NestedScrollView 可以有灵活的配置方式。

默认值为 false。

### scrollBehavior

{@macro flutter.widgets.scrollable.scrollBehavior}

继承的 [ScrollConfiguration] 的 [ScrollBehavior] 默认会被修改为不应用 [Scrollbar]。这是因为 NestedScrollView 无法假定外层与内层 [Scrollable] 组件的配置方式，尤其是无法确定应将它们视为一个整体的可滚动视图，还是各自独立、需要各自不同行为的两个视图。

### scrollDirection

{@macro flutter.widgets.scroll_view.scrollDirection}

该属性仅适用于由 [headerSliverBuilder] 返回的各 sliver 组成的外层滚动视图的 [Axis]，因为内层滚动视图并非由 [NestedScrollView] 直接配置。若希望两者沿同一方向滚动，需要以同样的方式配置 [body] 的滚动视图。这使得 NestedScrollView 可以有灵活的配置方式。
