---
title: DragAnchorStrategy
slug: DragAnchorStrategy-typedef
---

```dart
typedef DragAnchorStrategy =
    Offset Function(
      Draggable<Object> draggable,
      BuildContext context,
      Offset position,
    )
```

用于确定 [Draggable] 拖动起点的策略签名。

由 [Draggable.dragAnchorStrategy] 使用。

内置两种策略：

- [childDragAnchorStrategy]：将反馈组件锚定在原始子组件所在位置显示。

- [pointerDragAnchorStrategy]：将反馈组件锚定在发起拖动的触点位置显示。
