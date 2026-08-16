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

将反馈组件锚定在原始子组件所在位置显示。

如果 feedback 与 child 相同，这意味着拖动开始时反馈组件会与原始子组件完全重合。

这是默认的 [DragAnchorStrategy]。

另请参阅：

- [DragAnchorStrategy]，此函数所实现的 typedef。
- [Draggable.dragAnchorStrategy]，这是它的一个内置取值。
