---
title: SliverLayoutBuilder
slug: SliverLayoutBuilder-class
---

Builds a sliver widget tree that can depend on its own [SliverConstraints].

Similar to the [LayoutBuilder] widget except its builder should return a sliver widget, and [SliverLayoutBuilder] is itself a sliver. The framework calls the [builder] function at layout time and provides the current [SliverConstraints]. The [SliverLayoutBuilder]'s final [SliverGeometry] will match the [SliverGeometry] of its child.

{@macro flutter.widgets.ConstrainedLayoutBuilder}

See also:

- [LayoutBuilder], the non-sliver version of this widget.

## 构造函数

### new

```dart
const SliverLayoutBuilder({
  Key? key,
  required Widget Function(BuildContext context, ConstraintType constraints)
  builder,
})
```

Creates a sliver widget that defers its building until layout.

