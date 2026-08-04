---
title: ConstrainedLayoutBuilder
slug: ConstrainedLayoutBuilder-class
---

A specialized [AbstractLayoutBuilder] whose widget subtree depends on the incoming [ConstraintType] that will be imposed on the widget.

{@template flutter.widgets.ConstrainedLayoutBuilder}
The [builder] function is called in the following situations:

- The first time the widget is laid out.
- When the parent widget passes different layout constraints.
- When the parent widget updates this widget and [updateShouldRebuild] returns `true`.
- When the dependencies that the [builder] function subscribes to change.

The [builder] function is _not_ called during layout if the parent passes the same constraints repeatedly.

In the event that an ancestor skips the layout of this subtree so the constraints become outdated, the `builder` rebuilds with the last known constraints.
{@endtemplate}

## 构造函数

### new

```dart
const ConstrainedLayoutBuilder({
  Key? key,
  required Widget Function(BuildContext context, ConstraintType constraints)
  builder,
})
```

Creates a widget that defers its building until layout.

