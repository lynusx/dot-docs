---
title: SliverReorderableList
slug: SliverReorderableList-class
---

一个允许用户以交互方式重新排序列表项的 sliver 列表。

应用程序需要为每个子组件（或子组件内部的一部分）包装一个拖拽监听器，用来识别条目拖拽的开始，并通过调用 [SliverReorderableListState.startItemDragReorder] 来启动重新排序。最简单的做法是用 [ReorderableDragStartListener] 或 [ReorderableDelayedDragStartListener] 包装每个子组件，它们会负责识别拖拽手势的开始，并调用列表状态的启动条目拖拽方法。

该组件的 [SliverReorderableListState] 可用于手动开始条目重新排序，或取消已经在进行中的拖拽。要引用 [SliverReorderableListState]，可以提供一个 [GlobalKey]，或在条目的 build 方法中使用静态方法 [SliverReorderableList.of]。

另请参阅：

- [ReorderableList]：允许用户重新排序其条目的普通组件列表。
- [ReorderableListView]：允许用户重新排序其条目的 Material Design 列表。

## 构造函数

### new

```dart
const SliverReorderableList({
  Key? key,
  required IndexedWidgetBuilder itemBuilder,
  ChildIndexGetter? findChildIndexCallback,
  required int itemCount,
  ReorderCallback? onReorder,
  ReorderCallback? onReorderItem,
  void Function(int)? onReorderStart,
  void Function(int)? onReorderEnd,
  double? itemExtent,
  ItemExtentBuilder? itemExtentBuilder,
  Widget? prototypeItem,
  ReorderItemProxyDecorator? proxyDecorator,
  ReorderDragBoundaryProvider? dragBoundaryProvider,
  double? autoScrollerVelocityScalar,
})
```

创建一个允许用户以交互方式重新排序条目的 sliver 列表。

[itemCount] 必须大于或等于零。

## 静态方法

### maybeOf

```dart
SliverReorderableListState? maybeOf(BuildContext context)
```

包含给定上下文的、离它最近的该类实例的状态。

该方法通常由 [SliverReorderableList] 的条目组件使用，用于响应用户输入以插入或移除条目。

如果给定上下文周围没有 [SliverReorderableList]，此函数将返回 null。

该方法可能开销较大（它会遍历元素树）。

另请参阅：

- [of]：一个类似的函数，如果找不到 [SliverReorderableList] 祖先，将会抛出异常。

### of

```dart
SliverReorderableListState of(BuildContext context)
```

包含给定上下文的、离它最近的该类实例的状态。

该方法通常由 [SliverReorderableList] 的条目组件使用，用于开始或取消条目拖拽操作。

如果给定上下文周围没有 [SliverReorderableList]，此函数在调试模式下将触发断言，在发布模式下将抛出异常。

该方法可能开销较大（它会遍历元素树）。

另请参阅：

- [maybeOf]：一个类似的函数，如果找不到 [SliverReorderableList] 祖先，将返回 null。

## 实例属性

### autoScrollerVelocityScalar

{@macro flutter.widgets.EdgeDraggingAutoScroller.velocityScalar}

{@template flutter.widgets.SliverReorderableList.autoScrollerVelocityScalar.default}
未设置或设为 null 时默认为 50。
{@endtemplate}

### dragBoundaryProvider

{@macro flutter.widgets.reorderable_list.dragBoundaryProvider}

### findChildIndexCallback

{@macro flutter.widgets.SliverChildBuilderDelegate.findChildIndexCallback}

### itemBuilder

{@macro flutter.widgets.reorderable_list.itemBuilder}

### itemCount

{@macro flutter.widgets.reorderable_list.itemCount}

### itemExtent

{@macro flutter.widgets.list_view.itemExtent}

### itemExtentBuilder

{@macro flutter.widgets.list_view.itemExtentBuilder}

### onReorder

{@macro flutter.widgets.reorderable_list.onReorder}

### onReorderEnd

{@macro flutter.widgets.reorderable_list.onReorderEnd}

### onReorderItem

{@macro flutter.widgets.reorderable_list.onReorderItem}

### onReorderStart

{@macro flutter.widgets.reorderable_list.onReorderStart}

### prototypeItem

{@macro flutter.widgets.list_view.prototypeItem}

### proxyDecorator

{@macro flutter.widgets.reorderable_list.proxyDecorator}
