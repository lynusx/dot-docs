---
title: ReorderableListView
slug: ReorderableListView-class
---

一个可让用户通过拖动交互式地重新排序其中项目的列表。

可在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=3fB1mxOsqJE)了解 [ReorderableListView] 的更多信息。

此示例展示了用户如何通过拖动来重新排序列表中的项目。当子组件被拖动到新位置时，会调用 [onReorderItem] 参数。

<callout-box>

{@macro material_ui.dartpad_guide}

{@example /example/lib/reorderable_list/reorderable_list_view.0.dart#body}

</callout-box>

默认情况下，在桌面平台上，每个项目顶部都会添加一个拖动手柄，用户可以抓住它来移动该项目。在移动平台上，不会添加拖动手柄，但用户长按项目的任意位置即可开始移动该项目。可以通过 [ReorderableListView.buildDefaultDragHandles] 控制是否显示拖动手柄。

所有列表项都必须有一个键。

此示例演示了如何使用 [ReorderableListView.proxyDecorator] 回调，在拖动过程中自定义列表项的外观。

<callout-box>

在拖动过程中，[ReorderableListView.proxyDecorator] 回调返回的组件会充当列表中该项目的"代理"（替代品）。该代理以原始列表项作为其子组件创建。此示例中的 [ReorderableListView.proxyDecorator] 回调与默认回调类似，区别在于它会更改代理项目的背景颜色。

{@macro material_ui.dartpad_guide}

{@example /example/lib/reorderable_list/reorderable_list_view.1.dart#body}

</callout-box>

此示例演示了如何使用 [ReorderableListView.proxyDecorator] 回调，在拖动过程中自定义 [Card] 的外观。

<callout-box>

默认的 [proxyDecorator] 会将被拖动的项目包裹在一个 [Material] 组件中，并为其阴影高度（elevation）添加动画。此示例演示了如何使用 [ReorderableListView.proxyDecorator] 回调来更新被拖动卡片的阴影高度，而无需插入新的 [Material] 组件。

{@macro material_ui.dartpad_guide}

{@example /example/lib/reorderable_list/reorderable_list_view.2.dart#body}

</callout-box>

## 构造函数

### new

```dart
ReorderableListView({
  super.key,
  required List<Widget> children,
  ReorderCallback? onReorder,
  ReorderCallback? onReorderItem,
  void Function(int index)? onReorderStart,
  void Function(int index)? onReorderEnd,
  double? itemExtent,
  ItemExtentBuilder? itemExtentBuilder,
  Widget? prototypeItem,
  ReorderItemProxyDecorator? proxyDecorator,
  bool buildDefaultDragHandles = true,
  EdgeInsets? padding,
  Widget? header,
  Widget? footer,
  Axis scrollDirection = Axis.vertical,
  bool reverse = false,
  ScrollController? scrollController,
  bool? primary,
  ScrollPhysics? physics,
  bool shrinkWrap = false,
  double anchor = 0.0,
  double? cacheExtent,
  ScrollCacheExtent? scrollCacheExtent,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  ScrollViewKeyboardDismissBehavior? keyboardDismissBehavior,
  String? restorationId,
  Clip clipBehavior = Clip.hardEdge,
  double? autoScrollerVelocityScalar,
  ReorderDragBoundaryProvider? dragBoundaryProvider,
  MouseCursor? mouseCursor,
})
```

通过预先构建好的组件列表创建一个可重新排序的列表。

此构造函数适用于子项数量较少的列表，因为构造 [List] 需要为列表视图中可能显示的每个子项都执行相应操作，而不只是为实际可见的子项。

另请参阅：

- [ReorderableListView.builder]，可用于构建一个按需在滚动列表时构建各项的可重新排序列表。

### builder

```dart
const ReorderableListView.builder({
  super.key,
  required IndexedWidgetBuilder itemBuilder,
  required int itemCount,
  ReorderCallback? onReorder,
  ReorderCallback? onReorderItem,
  void Function(int index)? onReorderStart,
  void Function(int index)? onReorderEnd,
  double? itemExtent,
  ItemExtentBuilder? itemExtentBuilder,
  Widget? prototypeItem,
  ReorderItemProxyDecorator? proxyDecorator,
  bool buildDefaultDragHandles = true,
  EdgeInsets? padding,
  Widget? header,
  Widget? footer,
  Axis scrollDirection = Axis.vertical,
  bool reverse = false,
  ScrollController? scrollController,
  bool? primary,
  ScrollPhysics? physics,
  bool shrinkWrap = false,
  double anchor = 0.0,
  double? cacheExtent,
  ScrollCacheExtent? scrollCacheExtent,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  ScrollViewKeyboardDismissBehavior? keyboardDismissBehavior,
  String? restorationId,
  Clip clipBehavior = Clip.hardEdge,
  double? autoScrollerVelocityScalar,
  ReorderDragBoundaryProvider? dragBoundaryProvider,
  MouseCursor? mouseCursor,
})
```

通过按需创建的组件项创建一个可重新排序的列表。

此构造函数适用于子项数量较多的列表视图，因为构建器仅会针对实际可见的子项被调用。

`itemBuilder` 回调只会以大于等于 0 且小于 `itemCount` 的索引被调用。

`itemBuilder` 应始终返回一个非空组件，并在被调用时真正创建组件实例。请避免使用返回预先构造好的组件的构建器；如果列表视图的子项是预先创建的，或是在创建 [ReorderableListView] 本身时一次性全部创建的，那么使用 [ReorderableListView] 构造函数会更高效。但更高效的做法是使用此构造函数的 `itemBuilder` 回调按需创建实例。

此示例使用 [ReorderableListView.builder] 构造函数创建了一个列表。借助 [IndexedWidgetBuilder]，列表项会按需惰性构建。

<callout-box>

{@macro material_ui.dartpad_guide}

{@example /example/lib/reorderable_list/reorderable_list_view.reorderable_list_view_builder.0.dart#body}

</callout-box>

另请参阅：

- [ReorderableListView]，可用于构建一个将所有项目传入构造函数的可重新排序列表。

## 实例属性

### anchor

零滚动偏移量的相对位置。

更多信息请参阅 [ScrollView.anchor]。

### autoScrollerVelocityScalar

{@macro flutter.widgets.EdgeDraggingAutoScroller.velocityScalar}

{@macro flutter.widgets.SliverReorderableList.autoScrollerVelocityScalar.default}

### buildDefaultDragHandles

如果为 true：在桌面平台上，每个项目的尾部边缘中央会叠加一个拖动手柄；在移动平台上，长按项目的任意位置即可开始拖动。

默认的桌面端拖动手柄只是一个由 [ReorderableDragStartListener] 包裹的 [Icons.drag_handle]。在移动平台上，则是整个项目都被 [ReorderableDelayedDragStartListener] 包裹。

要更改拖动手柄的外观或布局，可将此参数设为 false，并用 [ReorderableDragStartListener]、[ReorderableDelayedDragStartListener]，或 [ReorderableDragStartListener] 的自定义子类，包裹每个列表项或列表项内的某个组件。

以下示例指定了 `buildDefaultDragHandles: false`，并在每个项目的起始边缘使用一个 [Card] 作为该项目的拖动手柄。

<callout-box>

{@macro material_ui.dartpad_guide}

{@example /example/lib/reorderable_list/reorderable_list_view.build_default_drag_handles.0.dart#body}

</callout-box>

### cacheExtent

{@macro flutter.rendering.RenderViewportBase.cacheExtent}

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

默认为 [Clip.hardEdge]。

### dragBoundaryProvider

{@macro flutter.widgets.reorderable_list.dragBoundaryProvider}

### dragStartBehavior

{@macro flutter.widgets.scrollable.dragStartBehavior}

### footer

在列表项之后显示的、不可重新排序的页脚项目。

如果为空，则列表之后不会出现页脚。

### header

在列表项之前显示的、不可重新排序的页眉项目。

如果为空，则列表之前不会出现页眉。

### itemBuilder

{@macro flutter.widgets.reorderable_list.itemBuilder}

### itemCount

{@macro flutter.widgets.reorderable_list.itemCount}

### itemExtent

{@macro flutter.widgets.list_view.itemExtent}

### itemExtentBuilder

{@macro flutter.widgets.list_view.itemExtentBuilder}

### keyboardDismissBehavior

{@macro flutter.widgets.scroll_view.keyboardDismissBehavior}

如果 [keyboardDismissBehavior] 为空，则会回退到继承的 [ScrollBehavior.getKeyboardDismissBehavior]。

### mouseCursor

鼠标指针进入或悬停在拖动手柄上时使用的光标。

如果 [mouseCursor] 是一个 [WidgetStateMouseCursor]，则会针对以下 [WidgetState] 使用 [WidgetStateProperty.resolve]：

- [WidgetState.dragged]。

如果此属性为空，则悬停时使用 [SystemMouseCursors.grab]，拖动时使用 [SystemMouseCursors.grabbing]。

### onReorder

{@macro flutter.widgets.reorderable_list.onReorder}

### onReorderEnd

{@macro flutter.widgets.reorderable_list.onReorderEnd}

### onReorderItem

{@macro flutter.widgets.reorderable_list.onReorderItem}

### onReorderStart

{@macro flutter.widgets.reorderable_list.onReorderStart}

### padding

{@macro flutter.widgets.reorderable_list.padding}

### physics

{@macro flutter.widgets.scroll_view.physics}

### primary

{@macro material_ui.paginated_data_table.primary}

当 [scrollDirection] 为 [Axis.vertical] 且 [scrollController] 为空时，默认为 true。

### prototypeItem

{@macro flutter.widgets.list_view.prototypeItem}

### proxyDecorator

{@macro flutter.widgets.reorderable_list.proxyDecorator}

### restorationId

{@macro flutter.widgets.scrollable.restorationId}

### reverse

{@macro flutter.widgets.scroll_view.reverse}

### scrollCacheExtent

{@macro flutter.rendering.RenderViewportBase.scrollCacheExtent}

### scrollController

{@macro flutter.widgets.scroll_view.controller}

### scrollDirection

{@macro flutter.widgets.scroll_view.scrollDirection}

### shrinkWrap

{@macro flutter.widgets.scroll_view.shrinkWrap}
