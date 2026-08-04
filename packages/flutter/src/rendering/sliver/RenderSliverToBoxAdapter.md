---
title: RenderSliverToBoxAdapter
slug: RenderSliverToBoxAdapter-class
---

A [RenderSliver] that contains a single [RenderBox].

The child will not be laid out if it is not visible. It is sized according to the child's preferences in the main axis, and with a tight constraint forcing it to the dimensions of the viewport in the cross axis.

See also:

- [RenderSliver], which explains more about the Sliver protocol.
- [RenderBox], which explains more about the Box protocol.
- [RenderViewport], which allows [RenderSliver] objects to be placed inside a [RenderBox] (the opposite of this class).

## 构造函数

### new

```dart
RenderSliverToBoxAdapter({RenderBox? child})
```

Creates a [RenderSliver] that wraps a [RenderBox].

