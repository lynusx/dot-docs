---
title: ReorderableList
slug: ReorderableList-class
---

一个允许用户以交互方式重新排序列表项的可滚动容器。

该组件与由 [ListView.builder] 创建的组件类似，使用 [IndexedWidgetBuilder] 来创建每个条目。

应用程序需要为每个子组件（或子组件内部的一部分，例如拖拽手柄）包装一个拖拽监听器，用来识别条目拖拽的开始，并通过调用 [ReorderableListState.startItemDragReorder] 来启动重新排序。最简单的做法是用 [ReorderableDragStartListener] 或 [ReorderableDelayedDragStartListener] 包装每个子组件，它们会负责识别拖拽手势的开始，并调用列表状态的 [ReorderableListState.startItemDragReorder] 方法。

该组件的 [ReorderableListState] 可用于手动开始条目重新排序，或取消正在进行的拖拽。要引用 [ReorderableListState]，可以提供一个 [GlobalKey]，或在条目的 build 方法中使用静态方法 [ReorderableList.of]。

另请参阅：

- [SliverReorderableList]：允许用户重新排序其条目的 sliver 列表。
- [ReorderableListView]：允许用户重新排序其条目的 Material Design 列表。

## 构造函数

### new

```dart
const ReorderableList({
  Key? key,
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
  EdgeInsetsGeometry? padding,
  Axis scrollDirection = Axis.vertical,
  bool reverse = false,
  ScrollController? controller,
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
})
```

创建一个允许用户以交互方式重新排序列表项的可滚动容器。

[itemCount] 必须大于或等于零。

## 静态方法

### maybeOf

```dart
ReorderableListState? maybeOf(BuildContext context)
```

包含给定上下文的、离它最近的该类实例的状态。

该方法通常由 [ReorderableList] 的条目组件使用，用于响应用户输入以插入或移除条目。

如果给定上下文周围没有 [ReorderableList]，此函数将返回 null。

该方法可能开销较大（它会遍历元素树）。

另请参阅：

- [of]：一个类似的函数，如果找不到 [ReorderableList] 祖先，将会抛出异常。

### of

```dart
ReorderableListState of(BuildContext context)
```

包含给定上下文的、离它最近的该类实例的状态。

该方法通常由 [ReorderableList] 的条目组件使用，用于响应用户输入以插入或移除条目。

如果给定上下文周围没有 [ReorderableList]，此函数在调试模式下将触发断言，在发布模式下将抛出异常。

该方法可能开销较大（它会遍历元素树）。

另请参阅：

- [maybeOf]：一个类似的函数，如果找不到 [ReorderableList] 祖先，将返回 null。

## 实例属性

### anchor

{@macro flutter.widgets.scroll_view.anchor}

### autoScrollerVelocityScalar

{@macro flutter.widgets.EdgeDraggingAutoScroller.velocityScalar}

{@macro flutter.widgets.SliverReorderableList.autoScrollerVelocityScalar.default}

### cacheExtent

{@macro flutter.rendering.RenderViewportBase.cacheExtent}

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认为 [Clip.hardEdge]。

### controller

{@macro flutter.widgets.scroll_view.controller}

### dragBoundaryProvider

{@template flutter.widgets.reorderable_list.dragBoundaryProvider}
用于在拖放式重新排序过程中提供拖拽边界的回调。

如果为 null，将使用 `DragBoundary.forRectMaybeOf` 返回的委托。默认为 null。
{@endtemplate}

### dragStartBehavior

{@macro flutter.widgets.scrollable.dragStartBehavior}

### itemBuilder

{@template flutter.widgets.reorderable_list.itemBuilder}
按需调用，用于构建列表项组件。

列表项只有在滚动进入可见区域时才会被构建。

[IndexedWidgetBuilder] 的 index 参数表示条目在列表中的位置，取值范围是从零到 [itemCount] 减一。列表中的所有条目都必须有唯一的 [Key]，并且应当具有某种监听器来启动拖拽（通常是 [ReorderableDragStartListener] 或 [ReorderableDelayedDragStartListener]）。
{@endtemplate}

### itemCount

{@template flutter.widgets.reorderable_list.itemCount}
列表中条目的数量。

它必须是非负整数。为零时不显示任何内容，且组件不占用任何空间。
{@endtemplate}

### itemExtent

{@macro flutter.widgets.list_view.itemExtent}

### itemExtentBuilder

{@macro flutter.widgets.list_view.itemExtentBuilder}

### keyboardDismissBehavior

{@macro flutter.widgets.scroll_view.keyboardDismissBehavior}

如果 [keyboardDismissBehavior] 为 null，则会回退到继承的 [ScrollBehavior.getKeyboardDismissBehavior]。

### onReorder

{@template flutter.widgets.reorderable_list.onReorder}
列表用来报告某个列表项已被拖拽到列表中新位置的回调，应用程序应据此更新条目的顺序。

如果 `oldIndex` 在 `newIndex` 之前，那么从列表中移除 `oldIndex` 处的条目会使列表长度减一。具体实现在 `newIndex` 之前插入条目时需要考虑这一点。

该回调已被弃用，推荐使用 [onReorderItem]，它通过自动处理索引调整简化了重新排序的逻辑。迁移时，只需移除条目下移时对 `newIndex` 的手动调整即可。

例如：

```dart
onReorder: (int oldIndex, int newIndex) {
  if (newIndex > oldIndex) {
    newIndex -= 1;
  }

  // Handle reordering...
}
```

变为

```dart
onReorderItem: (int oldIndex, int newIndex) {
  // Handle reordering...
}
```

{@endtemplate}

### onReorderEnd

{@template flutter.widgets.reorderable_list.onReorderEnd}
在拖拽的条目被放下时调用的回调。

该回调的 index 参数是条目被放下时的索引。与 [onReorderItem] 不同，即使列表项被放回原位置，该回调也会被调用。

另请参阅：

- [onReorderStart]：在条目拖拽开始时调用。
- [onReorderItem]：报告列表项已被拖拽到新位置。
  {@endtemplate}

### onReorderItem

{@template flutter.widgets.reorderable_list.onReorderItem}
列表用来报告某个列表项已被拖拽到列表中新位置的回调，应用程序应据此更新条目的顺序。
{@endtemplate}

### onReorderStart

{@template flutter.widgets.reorderable_list.onReorderStart}
在条目拖拽开始时调用的回调。

该回调的 index 参数是被选中条目的索引。

另请参阅：

- [onReorderEnd]：在拖拽的条目被放下时调用。
- [onReorderItem]：报告列表项已被拖拽到新位置。
  {@endtemplate}

### padding

{@template flutter.widgets.reorderable_list.padding}
用于设置列表内容内边距的空间大小。

默认值为 `EdgeInsets.all(0)`。
{@endtemplate}

### physics

{@macro flutter.widgets.scroll_view.physics}

### primary

{@macro flutter.widgets.scroll_view.primary}

### prototypeItem

{@macro flutter.widgets.list_view.prototypeItem}

### proxyDecorator

{@template flutter.widgets.reorderable_list.proxyDecorator}
一个回调，允许应用程序在条目被拖拽时为其添加带动画效果的装饰。
{@endtemplate}

### restorationId

{@macro flutter.widgets.scrollable.restorationId}

### reverse

{@macro flutter.widgets.scroll_view.reverse}

### scrollCacheExtent

{@macro flutter.rendering.RenderViewportBase.scrollCacheExtent}

### scrollDirection

{@macro flutter.widgets.scroll_view.scrollDirection}

### shrinkWrap

{@macro flutter.widgets.scroll_view.shrinkWrap}
