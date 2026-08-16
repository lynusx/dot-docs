---
title: DragTarget
slug: DragTarget-class
---

一个在 [Draggable] 组件被放下时接收数据的组件。

当某个可拖拽对象被拖到某个拖拽目标之上时，会询问该拖拽目标是否愿意接受该可拖拽对象所携带的数据。如果用户确实将该可拖拽对象放在该拖拽目标之上（且该拖拽目标已表示愿意接受该可拖拽对象的数据），则会要求该拖拽目标接受该可拖拽对象的数据。

另请参阅：

- [Draggable]
- [LongPressDraggable]

## 构造函数

### new

```dart
const DragTarget({
  Key? key,
  required DragTargetBuilder<T> builder,
  DragTargetWillAccept<T>? onWillAccept,
  DragTargetWillAcceptWithDetails<T>? onWillAcceptWithDetails,
  DragTargetAccept<T>? onAccept,
  DragTargetAcceptWithDetails<T>? onAcceptWithDetails,
  DragTargetLeave<T>? onLeave,
  DragTargetMove<T>? onMove,
  HitTestBehavior hitTestBehavior = HitTestBehavior.translucent,
})
```

创建一个接收拖拽的组件。

## 实例属性

### builder

用于构建该组件内容的回调。

该 builder 可以根据被拖入该拖拽目标的内容构建不同的组件。

当某个可拖拽对象进入该目标时，会调用 [onWillAccept] 或 [onWillAcceptWithDetails]。如果返回 true，则该数据会出现在 `candidateData` 中，否则会出现在 `rejectedData` 中。

通常，该 builder 会检查 `candidateData` 和 `rejectedData`，并构建一个用于指示将 `candidateData` 放到该目标上会产生何种结果的组件。

`candidateData` 和 `rejectedData` 均为 [List] 类型，以支持同时进行多个拖拽。

如果 `candidateData` 或 `rejectedData` 中出现了意外的 `null` 值，请确保 [Draggable] 的 `data` 参数不为 `null`。

### hitTestBehavior

命中测试期间的行为方式。

默认值为 [HitTestBehavior.translucent]。

### onAccept

当有可接受的数据被放到该拖拽目标上时调用。如果 `data` 为 `null`，则不会调用此回调。

与 [onAcceptWithDetails] 等效，但只包含数据本身。

### onAcceptWithDetails

当有可接受的数据被放到该拖拽目标上时调用。如果 `data` 为 `null`，则不会调用此回调。

与 [onAccept] 等效，但会以 [DragTargetDetails] 的形式提供包含数据在内的相关信息。

### onLeave

当某个正在该目标上方拖拽的数据离开该目标时调用。

### onMove

当某个 [Draggable] 在该 [DragTarget] 内移动时调用。如果 `data` 为 `null`，则不会调用此回调。

这包括进入和离开该目标的情形。

### onWillAccept

用于判断本组件是否有兴趣接收某个正在该拖拽目标上方拖拽的数据的回调。

当某个数据进入该目标时调用。之后，如果该数据被放下，会接着调用 [onAccept] 和 [onAcceptWithDetails]；如果拖拽离开该目标，则会调用 [onLeave]。

与 [onWillAcceptWithDetails] 等效，但只包含数据本身。

如果已提供 [onWillAcceptWithDetails]，则不得再提供此项。

### onWillAcceptWithDetails

用于判断本组件是否有兴趣接收某个正在该拖拽目标上方拖拽的数据的回调。

当某个数据进入该目标时调用。之后，如果该数据被放下，会接着调用 [onAccept] 和 [onAcceptWithDetails]；如果拖拽离开该目标，则会调用 [onLeave]。

与 [onWillAccept] 等效，但会以 [DragTargetDetails] 的形式提供包含数据在内的相关信息。

如果已提供 [onWillAccept]，则不得再提供此项。
