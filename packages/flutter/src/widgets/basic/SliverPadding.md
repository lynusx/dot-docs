---
title: SliverPadding
slug: SliverPadding-class
---

A sliver that applies padding on each side of another sliver.

Slivers are special-purpose widgets that can be combined using a [CustomScrollView] to create custom scroll effects. A [SliverPadding] is a basic sliver that insets another sliver by applying padding on each side.

{@macro flutter.rendering.RenderSliverEdgeInsetsPadding}

See also:

- [CustomScrollView], which displays a scrollable list of slivers.
- [Padding], the box version of this widget.

## 构造函数

### new

```dart
const SliverPadding({
  Key? key,
  required EdgeInsetsGeometry padding,
  Widget? sliver,
})
```

Creates a sliver that applies padding on each side of another sliver.

## 实例属性

### padding
The amount of space by which to inset the child sliver.

