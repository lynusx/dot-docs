---
title: pointerDragAnchorStrategy
slug: pointerDragAnchorStrategy-function
---

```dart
Offset pointerDragAnchorStrategy(
  Draggable<Object> draggable,
  BuildContext context,
  Offset position,
)
```

将反馈组件锚定在发起拖动的触点位置显示。

如果 feedback 与 child 相同，这意味着拖动开始时反馈组件的左上角会位于手指下方。这通常不会与原始子组件完全重合，比如当子组件较大且触点不在其中心时。当反馈组件经过变换——向左移动其宽度的一半，并向上移动其宽度一半加上手指高度的距离——时，这种模式会很有用，因为这样一来，手指按下时看起来就像触摸反馈出现在手指上方一样。（如果反馈组件锚定在子组件而非手指上，却又相对原始子组件出现偏移，那看起来会很奇怪。）

另请参阅：

- [DragAnchorStrategy]，此函数所实现的 typedef。
- [Draggable.dragAnchorStrategy]，这是它的一个内置取值。
