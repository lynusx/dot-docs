---
title: DraggableDetails
slug: DraggableDetails-class
---

表示在该 [Draggable] 上发生某个特定指针事件时的详细信息。

其中包括该拖拽事件发生时指针移动的 [Velocity] 与 [Offset]，以及其 [DragTarget] 是否接受了它。

此外，这也是使用 [DragEndCallback] 的回调所对应的详细信息对象。

## 构造函数

### new

```dart
DraggableDetails({
  bool wasAccepted = false,
  required Velocity velocity,
  required Offset offset,
})
```

为 [DraggableDetails] 创建详细信息。

如果未指定 [wasAccepted]，其默认值为 `false`。

[velocity] 和 [offset] 参数都不能为 `null`。

## 实例属性

### offset

该特定指针事件在该可拖拽对象上发生时的全局位置。

### velocity

该特定指针事件在该可拖拽对象上发生时，指针移动的速度。

### wasAccepted

表示该 [DragTarget] 是否接受了该可拖拽对象。
