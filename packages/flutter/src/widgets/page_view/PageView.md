---
title: PageView
slug: PageView-class
---

一个按页组织、可滚动的列表。

page view 的每个子组件都会被强制设为与视口相同的大小。

你可以使用 [PageController] 来控制该视图中当前显示的是哪个页面。除了可以控制 [PageView] 内容的像素偏移量之外，[PageController] 还可以让你以页面为单位来控制偏移量，页面的增量以视口大小为单位。

[PageController] 还可以用于控制 [PageController.initialPage]（决定 [PageView] 首次构建时显示哪个页面）以及 [PageController.viewportFraction]（以视口大小的比例形式决定各页面的大小）。

{@youtube 560 315 https://www.youtube.com/watch?v=J1gE9xvph-A}

{@tool dartpad}
这是一个 [PageView] 的示例。它会在三个可水平滚动的页面中各创建一个居中的 [Text]。

** See code in examples/api/lib/widgets/page_view/page_view.0.dart **
{@end-tool}

## 在会话期间持久化滚动位置

可滚动视图会尝试使用 [PageStorage] 持久化其滚动位置。对于 [PageView]，可以通过在 [controller] 上将 [PageController.keepPage] 设为 false 来禁用此功能。如果启用了此功能，建议为该组件的 [key] 使用 [PageStorageKey]，以帮助区分不同的可滚动视图。

另请参阅：

- [PageController]，用于控制视图中当前显示的是哪个页面。
- [SingleChildScrollView]，当你需要让单个子组件可滚动时使用。
- [ListView]，用于可滚动的盒状列表。
- [GridView]，用于可滚动的盒状网格。
- [ScrollNotification] 和 [NotificationListener]，可用于在不使用 [ScrollController] 的情况下监视滚动位置。

## 构造函数

### new

```dart
PageView({
  Key? key,
  Axis scrollDirection = Axis.horizontal,
  bool reverse = false,
  PageController? controller,
  ScrollPhysics? physics,
  bool pageSnapping = true,
  ValueChanged<int>? onPageChanged,
  List<Widget> children = const <Widget>[],
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  bool allowImplicitScrolling = false,
  ScrollCacheExtent? scrollCacheExtent,
  String? restorationId,
  Clip clipBehavior = Clip.hardEdge,
  HitTestBehavior hitTestBehavior = HitTestBehavior.opaque,
  ScrollBehavior? scrollBehavior,
  bool padEnds = true,
})
```

根据显式给定的组件 [List]，创建一个按页组织、可滚动的列表。

此构造函数适用于子组件数量较少的 page view，因为构建 [List] 需要为该 page view 中可能显示的每一个子组件都完成相应的工作，而不仅仅是那些实际可见的子组件。

与框架中的其他组件一样，该组件期望 [children] 列表在传入这里之后不会再被修改。更多详情参见 [SliverChildListDelegate.children] 的文档。

{@template flutter.widgets.PageView.allowImplicitScrolling}
如果 [allowImplicitScrolling] 为 true，[PageView] 在无障碍（accessibility）滚动方面的表现会更接近 [ListView]，即隐式滚动操作会移动到下一个页面，而不是进入 [PageView] 的内容内部。
{@endtemplate}

### builder

```dart
PageView.builder({
  Key? key,
  Axis scrollDirection = Axis.horizontal,
  bool reverse = false,
  PageController? controller,
  ScrollPhysics? physics,
  bool pageSnapping = true,
  ValueChanged<int>? onPageChanged,
  required NullableIndexedWidgetBuilder itemBuilder,
  ChildIndexGetter? findChildIndexCallback,
  int? itemCount,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  bool allowImplicitScrolling = false,
  ScrollCacheExtent? scrollCacheExtent,
  String? restorationId,
  Clip clipBehavior = Clip.hardEdge,
  HitTestBehavior hitTestBehavior = HitTestBehavior.opaque,
  ScrollBehavior? scrollBehavior,
  bool padEnds = true,
})
```

使用按需创建的组件，创建一个按页组织、可滚动的列表。

此构造函数适用于子组件数量较大（或无限）的 page view，因为该 builder 只会针对实际可见的子组件被调用。

提供非空的 [itemCount] 可以让 [PageView] 计算出最大滚动范围。

[itemBuilder] 只会以大于等于零且小于 [itemCount] 的索引被调用。

{@macro flutter.widgets.ListView.builder.itemBuilder}

{@template flutter.widgets.PageView.findChildIndexCallback}
[findChildIndexCallback] 对应于 [SliverChildBuilderDelegate.findChildIndexCallback] 属性。如果为 null，当子组件 builder 返回的子组件顺序发生变化时，某个子组件可能无法映射到其已有的 [RenderObject]，这可能导致状态丢失。如果子组件的顺序日后可能会发生变化，就需要实现此回调。
{@endtemplate}

{@macro flutter.widgets.PageView.allowImplicitScrolling}

### custom

```dart
PageView.custom({
  Key? key,
  Axis scrollDirection = Axis.horizontal,
  bool reverse = false,
  PageController? controller,
  ScrollPhysics? physics,
  bool pageSnapping = true,
  ValueChanged<int>? onPageChanged,
  required SliverChildDelegate childrenDelegate,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  bool allowImplicitScrolling = false,
  ScrollCacheExtent? scrollCacheExtent,
  String? restorationId,
  Clip clipBehavior = Clip.hardEdge,
  HitTestBehavior hitTestBehavior = HitTestBehavior.opaque,
  ScrollBehavior? scrollBehavior,
  bool padEnds = true,
})
```

使用自定义的子组件模型，创建一个按页组织、可滚动的列表。

{@tool dartpad}
本示例展示了一个使用自定义 [SliverChildBuilderDelegate] 来支持子组件重新排序的 [PageView]。

** See code in examples/api/lib/widgets/page_view/page_view.1.dart **
{@end-tool}

{@macro flutter.widgets.PageView.allowImplicitScrolling}

## 实例属性

### allowImplicitScrolling

{@template flutter.widgets.PageView.allowImplicitScrolling}
控制该组件的各个页面是否响应 [RenderObject.showOnScreen]，从而支持隐式的无障碍滚动。

当此标志设为 false 时，当无障碍焦点到达当前页面的末尾、用户试图将焦点移动到下一个元素时，焦点会转移到 page view 之外的下一个组件。

当此标志设为 true 时，当无障碍焦点到达当前页面的末尾、用户试图将焦点移动到下一个元素时，焦点会转移到 page view 中的下一个页面。
{@endtemplate}

### childrenDelegate

为 [PageView] 提供子组件的委托（delegate）。

[PageView.custom] 构造函数允许你显式指定此委托。[PageView] 和 [PageView.builder] 构造函数则分别创建一个包装给定 [List] 或 [IndexedWidgetBuilder] 的 [childrenDelegate]。

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认值为 [Clip.hardEdge]。

### controller

一个可用于控制该 page view 滚动位置的对象。

### dragStartBehavior

{@macro flutter.widgets.scrollable.dragStartBehavior}

### hitTestBehavior

{@macro flutter.widgets.scrollable.hitTestBehavior}

默认值为 [HitTestBehavior.opaque]。

### onPageChanged

每当视口中心的页面发生变化时调用。

### padEnds

是否在列表两端添加内边距（padding）。

如果此项设为 true，且 [PageController.viewportFraction] < 1.0，则会添加内边距，使得第一个和最后一个子 sliver 在分别滚动到起始端或末端时，能位于视口的中心。

如果 [PageController.viewportFraction] >= 1.0，此属性不起作用。

此属性默认值为 true。

### pageSnapping

设为 false 可禁用页面吸附（snapping），这对自定义滚动行为很有用。

如果 [padEnds] 为 false 且 [PageController.viewportFraction] < 1.0，页面会吸附到视口的起始位置；否则，页面会吸附到视口的中心位置。

### physics

该 page view 应如何响应用户输入。

例如，它决定了在用户停止拖动 page view 后，该 page view 会如何继续播放动画。

在使用之前，这些物理效果会通过 [PageScrollPhysics] 被修改为可吸附到页面边界。

如果为 [scrollBehavior] 提供了显式的 [ScrollBehavior]，则该行为所提供的 [ScrollPhysics] 会在 [physics] 之后优先生效。

默认值与平台惯例保持一致。

### restorationId

{@macro flutter.widgets.scrollable.restorationId}

### reverse

该 page view 是否沿阅读方向滚动。

例如，如果阅读方向为从左到右，且 [scrollDirection] 为 [Axis.horizontal]，那么当 [reverse] 为 false 时，该 page view 从左向右滚动；当 [reverse] 为 true 时，则从右向左滚动。

类似地，如果 [scrollDirection] 为 [Axis.vertical]，那么当 [reverse] 为 false 时，该 page view 从上向下滚动；当 [reverse] 为 true 时，则从下向上滚动。

默认值为 false。

### scrollBehavior

{@macro flutter.widgets.scrollable.scrollBehavior}

默认情况下，继承的 [ScrollConfiguration] 的 [ScrollBehavior] 会被修改为不应用 [Scrollbar]。

### scrollCacheExtent

{@macro flutter.rendering.RenderViewportBase.scrollCacheExtent}

在 [PageView] 中，默认的 [scrollCacheExtent] 使用 [ScrollCacheExtent.viewport]，其值表示在可见区域之外需要缓存的视口长度数量。

当 [PageController.viewportFraction] 为 1.0（默认值）时，这相当于页面的数量。例如，`ScrollCacheExtent.viewport(2.0)` 会在可见页面的前后各缓存 2 个页面。

当 [PageController.viewportFraction] 小于 1.0 时，单个视口中可能会显示多个页面，因此 `ScrollCacheExtent.viewport(1.0)` 可能会在每个方向上缓存不止一个额外的页面。

也可以使用 [ScrollCacheExtent.pixels]，以逻辑像素（而不是视口大小）来指定缓存范围。

如果指定了 [scrollCacheExtent]，其值必须与 [allowImplicitScrolling] 保持一致：当 [allowImplicitScrolling] 为 true 时，该值必须大于 0.0；当 [allowImplicitScrolling] 为 false 时，该值必须为 0.0。

如果 [allowImplicitScrolling] 为 true，默认值为 `ScrollCacheExtent.viewport(1.0)`；如果 [allowImplicitScrolling] 为 false，默认值为 `ScrollCacheExtent.viewport(0.0)`。

### scrollDirection

可滚动视图的偏移量随每个页面增加所沿的 [Axis]。

关于正在发生的实际滚动方向，参见 [ScrollDirection]。

默认值为 [Axis.horizontal]。
