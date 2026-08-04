---
title: RenderWrap
slug: RenderWrap-class
---

Displays its children in multiple horizontal or vertical runs.

A [RenderWrap] lays out each child and attempts to place the child adjacent to the previous child in the main axis, given by [direction], leaving [spacing] space in between. If there is not enough space to fit the child, [RenderWrap] creates a new _run_ adjacent to the existing children in the cross axis.

After all the children have been allocated to runs, the children within the runs are positioned according to the [alignment] in the main axis and according to the [crossAxisAlignment] in the cross axis.

The runs themselves are then positioned in the cross axis according to the [runSpacing] and [runAlignment].

## 构造函数

### new

```dart
RenderWrap({
  List<RenderBox>? children,
  Axis direction = Axis.horizontal,
  WrapAlignment alignment = WrapAlignment.start,
  double spacing = 0.0,
  WrapAlignment runAlignment = WrapAlignment.start,
  double runSpacing = 0.0,
  WrapCrossAlignment crossAxisAlignment = WrapCrossAlignment.start,
  TextDirection? textDirection,
  VerticalDirection verticalDirection = VerticalDirection.down,
  Clip clipBehavior = Clip.none,
})
```

Creates a wrap render object.

By default, the wrap layout is horizontal and both the children and the runs are aligned to the start.

## 实例属性

### alignment
no setter
How the children within a run should be placed in the main axis.

For example, if [alignment] is [WrapAlignment.center], the children in each run are grouped together in the center of their run in the main axis.

Defaults to [WrapAlignment.start].

See also:

- [runAlignment], which controls how the runs are placed relative to each other in the cross axis.
- [crossAxisAlignment], which controls how the children within each run are placed relative to each other in the cross axis.

### clipBehavior
no setter
{@macro flutter.material.Material.clipBehavior}

Defaults to [Clip.none].

### crossAxisAlignment
no setter
How the children within a run should be aligned relative to each other in the cross axis.

For example, if this is set to [WrapCrossAlignment.end], and the [direction] is [Axis.horizontal], then the children within each run will have their bottom edges aligned to the bottom edge of the run.

Defaults to [WrapCrossAlignment.start].

See also:

- [alignment], which controls how the children within each run are placed relative to each other in the main axis.
- [runAlignment], which controls how the runs are placed relative to each other in the cross axis.

### direction
no setter
The direction to use as the main axis.

For example, if [direction] is [Axis.horizontal], the default, the children are placed adjacent to one another in a horizontal run until the available horizontal space is consumed, at which point a subsequent children are placed in a new run vertically adjacent to the previous run.

### runAlignment
no setter
How the runs themselves should be placed in the cross axis.

For example, if [runAlignment] is [WrapAlignment.center], the runs are grouped together in the center of the overall [RenderWrap] in the cross axis.

Defaults to [WrapAlignment.start].

See also:

- [alignment], which controls how the children within each run are placed relative to each other in the main axis.
- [crossAxisAlignment], which controls how the children within each run are placed relative to each other in the cross axis.

### runSpacing
no setter
How much space to place between the runs themselves in the cross axis.

For example, if [runSpacing] is 10.0, the runs will be spaced at least 10.0 logical pixels apart in the cross axis.

If there is additional free space in the overall [RenderWrap] (e.g., because the wrap has a minimum size that is not filled), the additional free space will be allocated according to the [runAlignment].

Defaults to 0.0.

### spacing
no setter
How much space to place between children in a run in the main axis.

For example, if [spacing] is 10.0, the children will be spaced at least 10.0 logical pixels apart in the main axis.

If there is additional free space in a run (e.g., because the wrap has a minimum size that is not filled or because some runs are longer than others), the additional free space will be allocated according to the [alignment].

Defaults to 0.0.

### textDirection
no setter
Determines the order to lay children out horizontally and how to interpret `start` and `end` in the horizontal direction.

If the [direction] is [Axis.horizontal], this controls the order in which children are positioned (left-to-right or right-to-left), and the meaning of the [alignment] property's [WrapAlignment.start] and [WrapAlignment.end] values.

If the [direction] is [Axis.horizontal], and either the [alignment] is either [WrapAlignment.start] or [WrapAlignment.end], or there's more than one child, then the [textDirection] must not be null.

If the [direction] is [Axis.vertical], this controls the order in which runs are positioned, the meaning of the [runAlignment] property's [WrapAlignment.start] and [WrapAlignment.end] values, as well as the [crossAxisAlignment] property's [WrapCrossAlignment.start] and [WrapCrossAlignment.end] values.

If the [direction] is [Axis.vertical], and either the [runAlignment] is either [WrapAlignment.start] or [WrapAlignment.end], the [crossAxisAlignment] is either [WrapCrossAlignment.start] or [WrapCrossAlignment.end], or there's more than one child, then the [textDirection] must not be null.

### verticalDirection
no setter
Determines the order to lay children out vertically and how to interpret `start` and `end` in the vertical direction.

If the [direction] is [Axis.vertical], this controls which order children are painted in (down or up), the meaning of the [alignment] property's [WrapAlignment.start] and [WrapAlignment.end] values.

If the [direction] is [Axis.vertical], and either the [alignment] is either [WrapAlignment.start] or [WrapAlignment.end], or there's more than one child, then the [verticalDirection] must not be null.

If the [direction] is [Axis.horizontal], this controls the order in which runs are positioned, the meaning of the [runAlignment] property's [WrapAlignment.start] and [WrapAlignment.end] values, as well as the [crossAxisAlignment] property's [WrapCrossAlignment.start] and [WrapCrossAlignment.end] values.

If the [direction] is [Axis.horizontal], and either the [runAlignment] is either [WrapAlignment.start] or [WrapAlignment.end], the [crossAxisAlignment] is either [WrapCrossAlignment.start] or [WrapCrossAlignment.end], or there's more than one child, then the [verticalDirection] must not be null.

