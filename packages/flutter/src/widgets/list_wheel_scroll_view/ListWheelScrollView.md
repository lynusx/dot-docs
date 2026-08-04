---
title: ListWheelScrollView
slug: ListWheelScrollView-class
---

A box in which children on a wheel can be scrolled.

This widget is similar to a [ListView] but with the restriction that all children must be the same size along the scrolling axis.

{@youtube 560 315 https://www.youtube.com/watch?v=dUhmWAz4C7Y}

When the list is at the zero scroll offset, the first child is aligned with the middle of the viewport. When the list is at the final scroll offset, the last child is aligned with the middle of the viewport.

The children are rendered as if rotating on a wheel instead of scrolling on a plane.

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

Constructs a list in which children are scrolled a wheel. Its children are passed to a delegate and lazily built during layout.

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

Constructs a list in which children are scrolled a wheel. Its children are managed by a delegate and are lazily built during layout.

## 实例属性

### changeReportingBehavior
The behavior of reporting the selected item index.

This determines when the [onSelectedItemChanged] callback is called. Defaults to [ChangeReportingBehavior.onScrollUpdate].

### childDelegate
A delegate that helps lazily instantiating child.

### clipBehavior
{@macro flutter.material.Material.clipBehavior}

Defaults to [Clip.hardEdge].

### controller
Typically a [FixedExtentScrollController] used to control the current item.

A [FixedExtentScrollController] can be used to read the currently selected/centered child item and can be used to change the current item.

If none is provided, a new [FixedExtentScrollController] is implicitly created.

If a [ScrollController] is used instead of [FixedExtentScrollController], [ScrollNotification.metrics] will no longer provide [FixedExtentMetrics] to indicate the current item index and [onSelectedItemChanged] will not work.

To read the current selected item only when the value changes, use [onSelectedItemChanged].

### diameterRatio
{@macro flutter.rendering.RenderListWheelViewport.diameterRatio}

### dragStartBehavior
{@macro flutter.widgets.scrollable.dragStartBehavior}

### hitTestBehavior
{@macro flutter.widgets.scrollable.hitTestBehavior}

Defaults to [HitTestBehavior.opaque].

### itemExtent
Size of each child in the main axis.

Must be positive.

### magnification
{@macro flutter.rendering.RenderListWheelViewport.magnification}

### offAxisFraction
{@macro flutter.rendering.RenderListWheelViewport.offAxisFraction}

### onSelectedItemChanged
On optional listener that's called when the centered item changes.

### overAndUnderCenterOpacity
{@macro flutter.rendering.RenderListWheelViewport.overAndUnderCenterOpacity}

### perspective
{@macro flutter.rendering.RenderListWheelViewport.perspective}

### physics
How the scroll view should respond to user input.

For example, determines how the scroll view continues to animate after the user stops dragging the scroll view.

If an explicit [ScrollBehavior] is provided to [scrollBehavior], the [ScrollPhysics] provided by that behavior will take precedence after [physics].

Defaults to matching platform conventions.

### renderChildrenOutsideViewport
{@macro flutter.rendering.RenderListWheelViewport.renderChildrenOutsideViewport}

### restorationId
{@macro flutter.widgets.scrollable.restorationId}

### scrollBehavior
{@macro flutter.widgets.scrollable.scrollBehavior}

The [ScrollBehavior] of the inherited [ScrollConfiguration] will be modified by default to not apply a [Scrollbar].

### squeeze
{@macro flutter.rendering.RenderListWheelViewport.squeeze}

Defaults to 1.

### useMagnifier
{@macro flutter.rendering.RenderListWheelViewport.useMagnifier}

