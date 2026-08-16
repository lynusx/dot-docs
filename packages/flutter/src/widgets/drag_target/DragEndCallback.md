---
title: DragEndCallback
slug: DragEndCallback-typedef
---

```dart
typedef DragEndCallback = void Function(DraggableDetails details)
```

可拖动组件被放下时触发的回调签名。

[DraggableDetails] 中包含放下可拖动组件时指针的移动速度与偏移量；`details` 中还包含该可拖动组件是否被其 [DragTarget] 接受的信息。

由 [Draggable.onDragEnd] 使用。
