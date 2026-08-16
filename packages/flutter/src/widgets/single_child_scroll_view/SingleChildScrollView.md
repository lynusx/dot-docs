---
title: SingleChildScrollView
slug: SingleChildScrollView-class
---

一个可以让单个组件在其中滚动的盒子。

当你有一个通常应完全可见的单一盒子（例如时间选择器中的表盘）时，该组件很有用，但你需要确保在容器沿某一轴（滚动方向）变得太小时，它仍然可以滚动。

如果你需要在两个轴（主滚动方向以及交叉轴）上都进行收缩包裹，例如对话框或弹出菜单中可能出现的情况，该组件同样很有用。这种情况下，你可以将 [SingleChildScrollView] 与 [ListBody] 子组件搭配使用。

当你有一组子组件、且不需要交叉轴收缩包裹行为时（例如始终与屏幕等宽的滚动列表），可以考虑使用 [ListView]，它比包含许多子组件的 [ListBody] 或 [Column] 的 [SingleChildScrollView] 高效得多。

## 示例代码：将 [SingleChildScrollView] 与 [Column] 搭配使用

有时候，布局是围绕 [Column] 的弹性属性来设计的，但存在这样一种顾虑：在某些情况下，可能没有足够的空间来显示全部内容。这可能是因为某些设备的屏幕异常小，也可能是因为应用可以在纵横比与最初设想不同的横屏模式下使用，还可能是因为应用是在分屏模式下的一个小窗口中显示的。无论出于哪种原因，用 [SingleChildScrollView] 包裹布局都可能是合理的做法。

然而，这样做通常会导致 [Column]（它通常会尽可能地增大）与 [SingleChildScrollView]（它为其子组件提供了无限的空间）之间产生冲突。

要解决这一看似存在的冲突，有以下几种方法。这些方法只应在内容通常预期能容纳在屏幕上时使用，因为在这种情况下，基于 sliver 的 [ListView] 或 [CustomScrollView] 的惰性实例化预计不会带来任何性能上的好处。如果 viewport 通常预期会包含超出屏幕尺寸的内容，那么使用 [SingleChildScrollView] 的开销会非常大（这种情况下，[ListView] 可能是比 [Column] 更好的选择）。

### 让固定高度的内容居中、留白或对齐

如果内容具有固定（或固有）的尺寸，但需要使用 [Column] 的 [Flex] 布局模型进行留白、居中或以其他方式定位，可以使用以下方法：为 [Column] 提供一个最小尺寸，同时允许它在没有足够空间满足这些留白或对齐需求时收缩包裹内容。

使用 [LayoutBuilder] 来获取 viewport 的大小（通过 [SingleChildScrollView] 所看到的约束隐式获得，因为 viewport 通常会增长以适应其最大高度约束）。然后，在滚动视图内部，使用 [ConstrainedBox] 来设置 [Column] 的最小高度。

由于该 [Column] 没有 [Expanded] 子组件，因此它不会采用来自 [BoxConstraints.maxHeight] 的无限高度（viewport 不提供最大高度约束），而是会自动尝试收缩以适应其子组件。不过，它不能小于其 [BoxConstraints.minHeight]，因此它最终会取 [ConstrainedBox] 提供的最小高度与子组件高度之和两者中较大的一个。

如果子组件不足以填满该最小尺寸，[Column] 最终会按其 [Column.mainAxisAlignment] 参数所指定的方式来分配剩余空间。

{@tool dartpad}
在此示例中，子组件会被均匀留白排列，除非没有更多空间，此时它们会垂直堆叠并可以滚动。

使用这种方法时，[Expanded] 和 [Flexible] 并不适用，因为在这两种情况下，"可用空间"都是无限的（因为这是在 viewport 内）。下一节将介绍一种提供最大高度约束的方法。

** See code in examples/api/lib/widgets/single_child_scroll_view/single_child_scroll_view.0.dart **
{@end-tool}

### 扩展内容以填满 viewport

以下示例是在前一个示例的基础上构建的。除了为子 [Column] 提供最小尺寸外，还使用了 [IntrinsicHeight] 组件强制该列的高度恰好与其内容一致。这个约束与前面讨论的 [ConstrainedBox] 约束相结合，可确保该列要么与 viewport 一样大，要么与内容一样大，取两者中较大的一个。

必须同时使用这两个约束才能得到预期的效果。如果只指定了 [IntrinsicHeight]，那么当子组件小于整个屏幕时，该列就不会增长以填满整个 viewport。如果只使用了 viewport 的大小，那么当子组件比 viewport 大时，[Column] 就会溢出。

需要扩展以填满由此提供的剩余空间的组件，应包裹在 [Expanded] 组件中。

这种方法开销相当大，因为它或多或少要求 viewport 的内容被布局两次（一次是为了找出其固有尺寸，另一次是为了实际布局）。因此，该列中的组件数量应保持较少。另外，也可以把尺寸已知的部分子组件包裹在具有紧凑垂直约束的 [SizedBox] 中，这样固有尺寸算法在到达子树的这些部分时就可以提前结束计算。

{@tool dartpad}
在此示例中，该列要么与 viewport 一样大，要么与内容一样大，取两者中较大的一个。

** See code in examples/api/lib/widgets/single_child_scroll_view/single_child_scroll_view.1.dart **
{@end-tool}

{@macro flutter.widgets.ScrollView.PageStorage}

另请参阅：

- [ListView]，用于在滚动列表中处理多个子组件。
- [GridView]，用于在滚动网格中处理多个子组件。
- [PageView]，用于按页滚动的可滚动组件。
- [Scrollable]，用于处理任意的滚动效果。

## 构造函数

### new

```dart
const SingleChildScrollView({
  Key? key,
  Axis scrollDirection = Axis.vertical,
  bool reverse = false,
  EdgeInsetsGeometry? padding,
  bool? primary,
  ScrollPhysics? physics,
  ScrollController? controller,
  Widget? child,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  Clip clipBehavior = Clip.hardEdge,
  HitTestBehavior hitTestBehavior = HitTestBehavior.opaque,
  String? restorationId,
  ScrollViewKeyboardDismissBehavior? keyboardDismissBehavior,
})
```

创建一个可以让单个组件在其中滚动的盒子。

## 实例属性

### child

用于滚动的组件。

{@macro flutter.widgets.ProxyWidget.child}

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认值为 [Clip.hardEdge]。

### controller

可用于控制该滚动视图滚动到的位置的对象。

如果 [primary] 为 true，则该值必须为 null。

[ScrollController] 有多种用途。它可以用来控制初始滚动位置（参见 [ScrollController.initialScrollOffset]）；可以用来控制滚动视图是否应在 [PageStorage] 中自动保存和恢复其滚动位置（参见 [ScrollController.keepScrollOffset]）；可以用来读取当前的滚动位置（参见 [ScrollController.offset]），或改变它（参见 [ScrollController.animateTo]）。

### dragStartBehavior

{@macro flutter.widgets.scrollable.dragStartBehavior}

### hitTestBehavior

{@macro flutter.widgets.scrollable.hitTestBehavior}

默认值为 [HitTestBehavior.opaque]。

### keyboardDismissBehavior

{@macro flutter.widgets.scroll_view.keyboardDismissBehavior}

如果 [keyboardDismissBehavior] 为 null，则会回退到继承的 [ScrollBehavior.getKeyboardDismissBehavior]。

### padding

用于内嵌子组件的空间大小。

### physics

该滚动视图应如何响应用户输入。

例如，决定用户停止拖动滚动视图之后该滚动视图继续动画的方式。

默认情况下会匹配平台惯例。

### primary

{@macro flutter.widgets.scroll_view.primary}

### restorationId

{@macro flutter.widgets.scrollable.restorationId}

### reverse

该滚动视图是否沿阅读方向滚动。

例如，如果阅读方向为从左到右，且 [scrollDirection] 为 [Axis.horizontal]，那么当 [reverse] 为 false 时，滚动视图从左向右滚动；当 [reverse] 为 true 时，则从右向左滚动。

类似地，如果 [scrollDirection] 为 [Axis.vertical]，那么当 [reverse] 为 false 时，滚动视图从上向下滚动；当 [reverse] 为 true 时，则从下向上滚动。

默认值为 false。

### scrollDirection

{@macro flutter.widgets.scroll_view.scrollDirection}
