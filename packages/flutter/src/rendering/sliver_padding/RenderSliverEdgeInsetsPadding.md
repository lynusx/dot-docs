---
title: RenderSliverEdgeInsetsPadding
slug: RenderSliverEdgeInsetsPadding-class
---

Insets a [RenderSliver] by applying [resolvedPadding] on each side.

A [RenderSliverEdgeInsetsPadding] subclass wraps the [SliverGeometry.layoutExtent] of its child. Any incoming [SliverConstraints.overlap] is ignored and not passed on to the child.

{@template flutter.rendering.RenderSliverEdgeInsetsPadding}
Applying padding in the main extent of the viewport to slivers that have scroll effects is likely to have undesired effects. For example, wrapping a [SliverPersistentHeader] with `pinned:true` will cause only the appbar to stay pinned while the padding will scroll away.
{@endtemplate}

## 实例属性

### afterPadding
no setter
The padding in the scroll direction on the side furthest from the 0.0 scroll offset.

Only valid after layout has started, since before layout the render object doesn't know what direction it will be laid out in.

### beforePadding
no setter
The padding in the scroll direction on the side nearest the 0.0 scroll direction.

Only valid after layout has started, since before layout the render object doesn't know what direction it will be laid out in.

### crossAxisPadding
no setter
The total padding in the cross-axis direction. (In other words, for a vertical downwards-growing list, the sum of the padding on the left and right.)

Only valid after layout has started, since before layout the render object doesn't know what direction it will be laid out in.

### mainAxisPadding
no setter
The total padding in the [SliverConstraints.axisDirection]. (In other words, for a vertical downwards-growing list, the sum of the padding on the top and bottom.)

Only valid after layout has started, since before layout the render object doesn't know what direction it will be laid out in.

### resolvedPadding
no setter
The amount to pad the child in each dimension.

The offsets are specified in terms of visual edges, left, top, right, and bottom. These values are not affected by the [TextDirection].

Must not be null or contain negative values when [performLayout] is called.

