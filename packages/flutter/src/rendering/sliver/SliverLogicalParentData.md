---
title: SliverLogicalParentData
slug: SliverLogicalParentData-class
---

Parent data structure used by parents of slivers that position their children using layout offsets.

This data structure is optimized for fast layout. It is best used by parents that expect to have many children whose relative positions don't change even when the scroll offset does.

## 实例属性

### layoutOffset
The position of the child relative to the zero scroll offset.

The number of pixels from the zero scroll offset of the parent sliver (the line at which its [SliverConstraints.scrollOffset] is zero) to the side of the child closest to that offset. A [layoutOffset] can be null when it cannot be determined. The value will be set after layout.

In a typical list, this does not change as the parent is scrolled.

Defaults to null.

