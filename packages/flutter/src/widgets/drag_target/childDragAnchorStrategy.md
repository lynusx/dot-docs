---
title: childDragAnchorStrategy
slug: childDragAnchorStrategy-function
---

```dart
Offset childDragAnchorStrategy(
  Draggable<Object> draggable,
  BuildContext context,
  Offset position,
)
```

Display the feedback anchored at the position of the original child.

If feedback is identical to the child, then this means the feedback will exactly overlap the original child when the drag starts.

This is the default [DragAnchorStrategy].

See also:

- [DragAnchorStrategy], the typedef that this function implements.
- [Draggable.dragAnchorStrategy], for which this is a built-in value.

