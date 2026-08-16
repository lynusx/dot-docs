---
title: ScrollMetrics
slug: ScrollMetrics-mixin
---

对某个 [Scrollable] 内容的描述，有助于对其视口状态进行建模。

该类定义了一个当前位置 [pixels]，以及该位置被视为“在范围内”的取值区间。该区间的最小值为 [minScrollExtent]，最大值为 [maxScrollExtent]（含边界值）。视口沿 [axisDirection] 和 [axis] 所描述的方向和轴进行滚动。

如果 [pixels] 超出了这个定义的区间，[outOfRange] getter 将返回 true。如果 [pixels] 位置恰好等于 [minScrollExtent] 或 [maxScrollExtent]，[atEdge] getter 将返回 true。

视口在给定 [axis] 上的尺寸由 [viewportDimension] 描述。

上述这些值也以 [extentBefore]、[extentInside] 和 [extentAfter] 的形式暴露出来，这对于滚动条之类的使用场景可能更有用；例如可参见 [Scrollbar]。

{@tool dartpad}
本示例展示了当 [Viewport] 因调整大小而导致 [ScrollMetrics] 发生变化时，[ScrollMetricsNotification] 是如何被分发的。点击悬浮操作按钮可增大可滚动窗口的尺寸。

** See code in examples/api/lib/widgets/scroll_position/scroll_metrics_notification.0.dart **
{@end-tool}

另请参阅：

- [FixedScrollMetrics]，实现了此接口的不可变对象。

## 实例属性

### atEdge

无 setter
[pixels] 值是否恰好位于 [minScrollExtent] 或 [maxScrollExtent] 处。

### axis

无 setter
该滚动视图滚动所沿的轴。

### axisDirection

无 setter
该滚动视图滚动的方向。

### devicePixelRatio

无 setter
与该度量对象关联的 [Scrollable] 所绘制到的视图的 [FlutterView.devicePixelRatio]。

### extentAfter

无 setter
可滚动区域中，概念上位于视口“下方”的内容量。即 [extentInside] 所描述内容之后的那部分内容。

### extentBefore

无 setter
可滚动区域中，概念上位于视口“上方”的内容量。即 [extentInside] 所描述内容之前的那部分内容。

### extentInside

无 setter
可滚动区域中，概念上位于视口“内部”的内容量（如果内容总量小于 [viewportDimension]，则包含空白部分）。

当 [outOfRange] 为 false 时，该值通常等于视口的范围（[viewportDimension]）；在过滚动时可能会小于该值。

该值始终为非负数，且小于或等于 [viewportDimension]。

### extentTotal

无 setter
可用内容的总量。

即 [extentBefore]、[extentInside] 和 [extentAfter] 三者之和（可能存在舍入误差）。

### hasContentDimensions

无 setter
[minScrollExtent] 和 [maxScrollExtent] 属性是否可用。

### hasPixels

无 setter
[pixels] 属性是否可用。

### hasViewportDimension

无 setter
[viewportDimension] 属性是否可用。

### maxScrollExtent

无 setter
[pixels] 在有效范围内的最大值。

[pixels] 的实际值可能会 [outOfRange]。

该值通常大于或等于 [minScrollExtent]。如果滚动没有边界，该值可以为无穷大。

对于像 [ListView.builder] 这样惰性构建内容的可滚动组件，该值可能只是一个估计值，会随着更多子组件被布局而发生变化。

### minScrollExtent

无 setter
[pixels] 在有效范围内的最小值。

[pixels] 的实际值可能会 [outOfRange]。

该值通常小于或等于 [maxScrollExtent]。如果滚动没有边界，该值可以为负无穷大。

### outOfRange

无 setter
[pixels] 值是否超出了 [minScrollExtent] 和 [maxScrollExtent] 所界定的范围。

### pixels

无 setter
当前滚动位置，以沿 [axisDirection] 方向的逻辑像素为单位。

### viewportDimension

无 setter
视口沿 [axisDirection] 方向的范围。

## 实例方法

### copyWith

```dart
ScrollMetrics copyWith({
  double? minScrollExtent,
  double? maxScrollExtent,
  double? pixels,
  double? viewportDimension,
  AxisDirection? axisDirection,
  double? devicePixelRatio,
})
```

创建一个与此对象具有相同属性的 [ScrollMetrics]。

如果此对象是可变的，但你想获取其当前状态的一份快照，这个方法会很有用。

具名参数允许在创建过程中调整这些值。这对于考察一些假设情形很有用，例如“如果原样应用这个增量，位置会不会 [outOfRange]？”。
