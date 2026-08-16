---
title: ScrollView
slug: ScrollView-class
---

一种将 [Scrollable] 和 [Viewport] 组合起来，用于创建单一方向上可交互滚动内容窗格的组件。

可滚动组件由三个部分组成：

1. [Scrollable] 组件，负责监听各种用户手势并实现滚动的交互设计。2. 视口组件，例如 [Viewport] 或 [ShrinkWrappingViewport]，负责实现滚动的视觉呈现，仅显示滚动视图中部分组件。3. 一个或多个 sliver，即可以组合起来创建各种滚动效果（如列表、网格和可展开标题栏）的组件。

[ScrollView] 通过创建 [Scrollable] 和视口，并将 sliver 的创建交给其子类完成，从而协调这些部分。

要了解更多关于 sliver 的信息，请参阅 [CustomScrollView.slivers]。

要控制滚动视图的初始滚动偏移量，可提供一个设置了 [ScrollController.initialScrollOffset] 属性的 [controller]。

{@template flutter.widgets.ScrollView.PageStorage}

## 会话期间保持滚动位置

滚动视图会尝试使用 [PageStorage] 保持其滚动位置。可以通过将 [controller] 上的 [ScrollController.keepScrollOffset] 设为 false 来禁用此行为。如果启用了该功能，建议为此组件的 [key] 使用 [PageStorageKey]，以帮助区分不同的滚动视图。
{@endtemplate}

另请参阅：

- [ListView]，常用的 [ScrollView]，显示子组件的可滚动线性列表。
- [PageView]，一个滚动列表，其中每个子组件的尺寸都与视口相同。
- [GridView]，显示子组件可滚动二维数组的 [ScrollView]。
- [CustomScrollView]，使用 sliver 创建自定义滚动效果的 [ScrollView]。
- [ScrollNotification] 与 [NotificationListener]，可用于在不使用 [ScrollController] 的情况下监视滚动位置。
- [TwoDimensionalScrollView]，一种类似的 [ScrollView] 组件，可在二维方向上滚动。

## 构造函数

### new

```dart
const ScrollView({
  Key? key,
  Axis scrollDirection = Axis.vertical,
  bool reverse = false,
  ScrollController? controller,
  bool? primary,
  ScrollPhysics? physics,
  ScrollBehavior? scrollBehavior,
  bool shrinkWrap = false,
  Key? center,
  double anchor = 0.0,
  double? cacheExtent,
  ScrollCacheExtent? scrollCacheExtent,
  int? semanticChildCount,
  SliverPaintOrder paintOrder = SliverPaintOrder.firstIsTop,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  ScrollViewKeyboardDismissBehavior? keyboardDismissBehavior,
  String? restorationId,
  Clip clipBehavior = Clip.hardEdge,
  HitTestBehavior hitTestBehavior = HitTestBehavior.opaque,
})
```

创建一个可滚动的组件。

如果未提供 [controller]，则 [ScrollView.primary] 参数对垂直滚动视图默认为 true。如果 [primary] 被显式设置为 true，则 [controller] 参数必须为 null。如果 [primary] 为 true，则组件周围最近的 [PrimaryScrollController] 会附加到此滚动视图上。

如果 [shrinkWrap] 参数为 true，则 [center] 参数必须为 null。

[anchor] 参数必须在 0 到 1（含两端）的范围内。

## 实例属性

### anchor

{@template flutter.widgets.scroll_view.anchor}
零滚动偏移量的相对位置。

例如，如果 [anchor] 为 0.5，且由 [scrollDirection] 和 [reverse] 决定的 [AxisDirection] 是 [AxisDirection.down] 或 [AxisDirection.up]，那么零滚动偏移量会在视口中垂直居中。如果 [anchor] 为 1.0，且轴方向为 [AxisDirection.right]，那么零滚动偏移量位于视口的左边缘。

大多数滚动视图默认按 [GrowthDirection.forward] 排序。更改 [ScrollView.anchor]、[ScrollView.center] 之一或两者的默认值，可以将滚动视图配置为 [GrowthDirection.reverse]。

{@tool dartpad}
此示例展示了一个 [CustomScrollView]，其 [AppBar.bottom] 中带有可切换 [AxisDirection] 的 [Radio] 按钮，用以演示不同的配置。[CustomScrollView.anchor] 和 [CustomScrollView.center] 属性也被设置为使零滚动偏移量位于视口中间，两侧分别演示 [GrowthDirection.forward] 和 [GrowthDirection.reverse]。与 [CustomScrollView.center] key 相同的 sliver 会被定位在 [CustomScrollView.anchor] 处。

** See code in examples/api/lib/rendering/growth_direction/growth_direction.0.dart **
{@end-tool}
{@endtemplate}

### cacheExtent

{@macro flutter.rendering.RenderViewportBase.cacheExtent}

### center

[GrowthDirection.forward] 生长方向上的第一个子组件。

[center] 之后的子组件会相对于 [center]，按由 [scrollDirection] 和 [reverse] 决定的 [AxisDirection] 放置。[center] 之前的子组件会相对于 [center]，按相反的轴方向放置。这使得 [center] 成为生长方向的拐点。

[center] 必须是 [buildSlivers] 构建的某个 sliver 的 key。

在 [ScrollView] 的内置子类中，只有 [CustomScrollView] 支持 [center]；对于该类，给定的 key 必须是 [CustomScrollView.slivers] 列表中某个 sliver 的 key。

大多数滚动视图默认按 [GrowthDirection.forward] 排序。更改 [ScrollView.anchor]、[ScrollView.center] 之一或两者的默认值，可以将滚动视图配置为 [GrowthDirection.reverse]。

{@tool dartpad}
此示例展示了一个 [CustomScrollView]，其 [AppBar.bottom] 中带有可切换 [AxisDirection] 的 [Radio] 按钮，用以演示不同的配置。[CustomScrollView.anchor] 和 [CustomScrollView.center] 属性也被设置为使零滚动偏移量位于视口中间，两侧分别演示 [GrowthDirection.forward] 和 [GrowthDirection.reverse]。与 [CustomScrollView.center] key 相同的 sliver 会被定位在 [CustomScrollView.anchor] 处。

** See code in examples/api/lib/rendering/growth_direction/growth_direction.0.dart **
{@end-tool}

另请参阅：

- [anchor]，控制 [center] 在视口中的对齐方式。

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认为 [Clip.hardEdge]。

### controller

{@template flutter.widgets.scroll_view.controller}
用于控制此滚动视图滚动到的位置的对象。

如果 [primary] 为 true，则必须为 null。

[ScrollController] 具有多种用途。它可用于控制初始滚动位置（参见 [ScrollController.initialScrollOffset]）；可用于控制滚动视图是否应在 [PageStorage] 中自动保存和恢复其滚动位置（参见 [ScrollController.keepScrollOffset]）；也可用于读取当前滚动位置（参见 [ScrollController.offset]）或更改它（参见 [ScrollController.animateTo]）。
{@endtemplate}

### dragStartBehavior

{@macro flutter.widgets.scrollable.dragStartBehavior}

### hitTestBehavior

{@macro flutter.widgets.scrollable.hitTestBehavior}

默认为 [HitTestBehavior.opaque]。

### keyboardDismissBehavior

{@template flutter.widgets.scroll_view.keyboardDismissBehavior}
[ScrollViewKeyboardDismissBehavior] 定义了此 [ScrollView] 自动关闭键盘的方式。
{@endtemplate}

如果 [keyboardDismissBehavior] 为 null，则会回退使用 [scrollBehavior]。如果该项也为 null，则会使用继承而来的 [ScrollBehavior.getKeyboardDismissBehavior]。

### paintOrder

{@macro flutter.rendering.RenderViewportBase.paintOrder}

默认为 [SliverPaintOrder.firstIsTop]。

### physics

{@template flutter.widgets.scroll_view.physics}
滚动视图应如何响应用户输入。

例如，决定了用户停止拖动滚动视图后，滚动视图如何继续动画。

默认匹配平台惯例。此外，如果 [primary] 为 false，那么当内容不足以滚动时用户无法滚动；而如果 [primary] 为 true，用户则始终可以尝试滚动。

要强制滚动视图始终可滚动（即便内容不足），效果类似于 [primary] 为 true 但又不必将其显式设为 true，可提供一个 [AlwaysScrollableScrollPhysics] 物理对象，如下所示：

```dart
  physics: const AlwaysScrollableScrollPhysics(),
```

要强制滚动视图使用默认平台惯例，并在内容不足时不可滚动（无论 [primary] 的值如何），可提供一个显式的 [ScrollPhysics] 对象，如下所示：

```dart
  physics: const ScrollPhysics(),
```

物理效果可以动态更改（通过在后续构建中提供新对象），但只有当所提供对象的 _类_ 发生变化时，新的物理效果才会生效。仅仅用不同的配置构造一个新实例，不足以使物理效果被重新应用。（这是因为最终使用的对象是动态生成的，这一过程可能相对昂贵，因此在每一帧都推测性地创建该对象来判断物理效果是否需要更新是低效的。）
{@endtemplate}

如果向 [scrollBehavior] 提供了显式的 [ScrollBehavior]，则该 behavior 提供的 [ScrollPhysics] 会在 [physics] 之后生效并具有优先权。

### primary

{@template flutter.widgets.scroll_view.primary}
是否是与父级 [PrimaryScrollController] 关联的主滚动视图。

当此值为 true 时，即便滚动视图没有足够的内容可供实际滚动，它依然是可滚动的。否则，默认情况下用户只有在视图内容足够时才能滚动。参见 [physics]。

同样，当此值为 true 时，该滚动视图会用于默认的 [ScrollAction]。如果某个 ScrollAction 没有被应用中其他已获得焦点的部分处理，就会使用此滚动视图来处理，例如执行 Page Up、Page Down 等 [Shortcuts] 按键事件时。

在 iOS 上，这还用于识别响应状态栏点击而滚动到顶部的滚动视图。

当 `controller` 提供了 [ScrollController] 时不能为 true，因为一个 ScrollView 只能关联一个 ScrollController。

设置为 false 会显式阻止继承任何 [PrimaryScrollController]。

默认为 null。当为 null 且未提供 controller 时，会使用 [PrimaryScrollController.shouldInherit] 来决定是否自动继承。

默认情况下，每个 [ModalRoute] 注入的 [PrimaryScrollController] 都被配置为在 [TargetPlatformVariant.mobile] 上，为处于 [Axis.vertical] 滚动方向的 ScrollView 自动继承。在应用中添加另一个 PrimaryScrollController 会覆盖其上层的 PrimaryScrollController。

以下视频包含了关于滚动控制器、PrimaryScrollController 组件及其对应用影响的更多信息：

{@youtube 560 315 https://www.youtube.com/watch?v=33_0ABjFJUU}

{@endtemplate}

### restorationId

{@macro flutter.widgets.scrollable.restorationId}

### reverse

{@template flutter.widgets.scroll_view.reverse}
滚动视图是否沿阅读方向滚动。

例如，如果阅读方向是从左到右，且 [scrollDirection] 为 [Axis.horizontal]，那么当 [reverse] 为 false 时滚动视图从左向右滚动，当 [reverse] 为 true 时从右向左滚动。

类似地，如果 [scrollDirection] 为 [Axis.vertical]，那么当 [reverse] 为 false 时滚动视图从上向下滚动，当 [reverse] 为 true 时从下向上滚动。

默认为 false。
{@endtemplate}

### scrollBehavior

{@macro flutter.widgets.scrollable.scrollBehavior}

### scrollCacheExtent

{@macro flutter.rendering.RenderViewportBase.scrollCacheExtent}

### scrollDirection

{@template flutter.widgets.scroll_view.scrollDirection}
滚动视图偏移量沿其增加的 [Axis]。

关于可能正在发生的实际滚动方向，请参阅 [ScrollDirection]。

默认为 [Axis.vertical]。
{@endtemplate}

### semanticChildCount

将贡献语义信息的子组件数量。

[ScrollView] 的某些子类型可以自动推断出这个值。例如 [ListView] 会使用子组件列表中的组件数量，而 [ListView.separated] 构造函数使用的则是该数量的一半。

对于 [CustomScrollView] 以及其他不接受构建器或组件列表的类型，必须显式提供子组件数量。如果该数量未知或无界，应保持不设置或设置为 null。

另请参阅：

- [SemanticsConfiguration.scrollChildCount]，对应的语义属性。

### shrinkWrap

{@template flutter.widgets.scroll_view.shrinkWrap}
滚动视图在 [scrollDirection] 方向上的尺寸是否应由所查看内容的大小决定。

如果滚动视图不进行收缩包裹，那么它会在 [scrollDirection] 方向上扩展到允许的最大尺寸。如果滚动视图在 [scrollDirection] 方向上具有无界约束，则 [shrinkWrap] 必须为 true。

对滚动视图的内容进行收缩包裹的开销要比扩展到最大允许尺寸大得多，因为内容在滚动过程中可能会扩张和收缩，这意味着每当滚动位置发生变化时，都需要重新计算滚动视图的尺寸。

默认为 false。

{@youtube 560 315 https://www.youtube.com/watch?v=LUqDNnv_dh0}
{@endtemplate}

## 实例方法

### buildSlivers

```dart
List<Widget> buildSlivers(BuildContext context)
```

构建要放置在视口内的组件列表。

子类应重写此方法，为视口内部构建 sliver。

要了解更多关于 sliver 的信息，请参阅 [CustomScrollView.slivers]。

### buildViewport

```dart
Widget buildViewport(
  BuildContext context,
  ViewportOffset offset,
  AxisDirection axisDirection,
  List<Widget> slivers,
)
```

构建视口。

子类可以重写此方法来改变视口的构建方式。默认实现在 [shrinkWrap] 为 true 时使用 [ShrinkWrappingViewport]，否则使用常规的 [Viewport]。

`offset` 参数是从 [Scrollable.viewportBuilder] 获取的值。

`axisDirection` 参数是从 [getDirection] 获取的值，该方法默认使用 [scrollDirection] 和 [reverse]。

`slivers` 参数是从 [buildSlivers] 获取的值。

### getDirection

```dart
AxisDirection getDirection(BuildContext context)
```

返回滚动视图滚动所沿的 [AxisDirection]。

将 [scrollDirection] 与 [reverse] 布尔值结合，得出具体的 [AxisDirection]。

如果 [scrollDirection] 为 [Axis.horizontal]，选择具体的 [AxisDirection] 时还会考虑环境中的 [Directionality]。例如，如果环境的 [Directionality] 为 [TextDirection.rtl]，那么非反转的 [AxisDirection] 为 [AxisDirection.left]，反转后的 [AxisDirection] 为 [AxisDirection.right]。
