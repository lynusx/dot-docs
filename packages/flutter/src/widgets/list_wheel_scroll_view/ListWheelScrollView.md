---
title: ListWheelScrollView
slug: ListWheelScrollView-class
---

一个可以让子项以转轮方式滚动的容器。

该组件类似于 [ListView]，但有一个限制：所有子项在滚动轴方向上的尺寸必须相同。

{@youtube 560 315 https://www.youtube.com/watch?v=dUhmWAz4C7Y}

当列表处于零滚动偏移量时，第一个子项与视口中央对齐。当列表处于最终滚动偏移量时，最后一个子项与视口中央对齐。

这些子项的渲染效果就像是在转轮上转动，而不是在平面上滚动。

## 构造函数

### new

```dart
ListWheelScrollView({
  Key? key,
  ScrollController? controller,
  ScrollPhysics? physics,
  double diameterRatio = RenderListWheelViewport.defaultDiameterRatio,
  double perspective = RenderListWheelViewport.defaultPerspective,
  double offAxisFraction = 0.0,
  bool useMagnifier = false,
  double magnification = 1.0,
  double overAndUnderCenterOpacity = 1.0,
  required double itemExtent,
  double squeeze = 1.0,
  ValueChanged<int>? onSelectedItemChanged,
  bool renderChildrenOutsideViewport = false,
  Clip clipBehavior = Clip.hardEdge,
  HitTestBehavior hitTestBehavior = HitTestBehavior.opaque,
  String? restorationId,
  ScrollBehavior? scrollBehavior,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  ChangeReportingBehavior changeReportingBehavior =
      ChangeReportingBehavior.onScrollUpdate,
  required List<Widget> children,
})
```

构造一个子项以转轮方式滚动的列表。其子项会被传递给委托，并在布局期间惰性构建。

### useDelegate

```dart
const ListWheelScrollView.useDelegate({
  Key? key,
  ScrollController? controller,
  ScrollPhysics? physics,
  double diameterRatio = RenderListWheelViewport.defaultDiameterRatio,
  double perspective = RenderListWheelViewport.defaultPerspective,
  double offAxisFraction = 0.0,
  bool useMagnifier = false,
  double magnification = 1.0,
  double overAndUnderCenterOpacity = 1.0,
  required double itemExtent,
  double squeeze = 1.0,
  ValueChanged<int>? onSelectedItemChanged,
  bool renderChildrenOutsideViewport = false,
  Clip clipBehavior = Clip.hardEdge,
  HitTestBehavior hitTestBehavior = HitTestBehavior.opaque,
  String? restorationId,
  ScrollBehavior? scrollBehavior,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  ChangeReportingBehavior changeReportingBehavior =
      ChangeReportingBehavior.onScrollUpdate,
  required ListWheelChildDelegate childDelegate,
})
```

构造一个子项以转轮方式滚动的列表。其子项由委托管理，并在布局期间惰性构建。

## 实例属性

### changeReportingBehavior

上报选中项索引的行为方式。

它决定了 [onSelectedItemChanged] 回调何时被调用。默认为 [ChangeReportingBehavior.onScrollUpdate]。

### childDelegate

帮助惰性实例化子项的委托。

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认为 [Clip.hardEdge]。

### controller

通常是用于控制当前项的 [FixedExtentScrollController]。

[FixedExtentScrollController] 可用于读取当前选中/居中的子项，也可用于更改当前项。

如果未提供，则会隐式创建一个新的 [FixedExtentScrollController]。

如果使用 [ScrollController] 而不是 [FixedExtentScrollController]，则 [ScrollNotification.metrics] 将不再提供 [FixedExtentMetrics] 来表示当前项索引，[onSelectedItemChanged] 也将无法工作。

如果只想在值发生变化时读取当前选中项，请使用 [onSelectedItemChanged]。

### diameterRatio

{@macro flutter.rendering.RenderListWheelViewport.diameterRatio}

### dragStartBehavior

{@macro flutter.widgets.scrollable.dragStartBehavior}

### hitTestBehavior

{@macro flutter.widgets.scrollable.hitTestBehavior}

默认为 [HitTestBehavior.opaque]。

### itemExtent

每个子项在主轴方向上的大小。

必须为正数。

### magnification

{@macro flutter.rendering.RenderListWheelViewport.magnification}

### offAxisFraction

{@macro flutter.rendering.RenderListWheelViewport.offAxisFraction}

### onSelectedItemChanged

一个可选的监听器，在居中项发生变化时被调用。

### overAndUnderCenterOpacity

{@macro flutter.rendering.RenderListWheelViewport.overAndUnderCenterOpacity}

### perspective

{@macro flutter.rendering.RenderListWheelViewport.perspective}

### physics

滚动视图应如何响应用户输入。

例如，它决定了用户停止拖动滚动视图后，该视图会以何种方式继续动画。

如果为 [scrollBehavior] 提供了显式的 [ScrollBehavior]，该行为所提供的 [ScrollPhysics] 将优先于 [physics] 生效。

默认与平台惯例保持一致。

### renderChildrenOutsideViewport

{@macro flutter.rendering.RenderListWheelViewport.renderChildrenOutsideViewport}

### restorationId

{@macro flutter.widgets.scrollable.restorationId}

### scrollBehavior

{@macro flutter.widgets.scrollable.scrollBehavior}

默认情况下，继承的 [ScrollConfiguration] 所对应的 [ScrollBehavior] 会被修改为不应用 [Scrollbar]。

### squeeze

{@macro flutter.rendering.RenderListWheelViewport.squeeze}

默认为 1。

### useMagnifier

{@macro flutter.rendering.RenderListWheelViewport.useMagnifier}
