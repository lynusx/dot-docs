---
title: DraggableScrollableNotification
slug: DraggableScrollableNotification-class
---

一个与 [DraggableScrollableSheet] 的 extent（即尺寸）以及滚动偏移量（即子列表的位置）相关的 [Notification]。

当面板尺寸发生变化时，[DraggableScrollableSheet] 组件会通知其祖先。当面板的 extent 因拖拽而变化时，该通知会沿部件树向上冒泡，这意味着给定的 [NotificationListener] 会收到所有后代 [DraggableScrollableSheet] 组件的通知。若只想关注最近的 [DraggableScrollableSheet] 后代所发出的通知，可检查该通知的 [depth] 属性是否为零。

当 [NotificationListener] 收到 extent 通知时，该监听者已经完成了 build 和布局，因此该组件此时再调用 [State.setState] 已为时过晚。任何试图根据 extent 通知来调整 build 或布局的操作，都会导致布局落后一帧，带来较差的用户体验。extent 通知主要用于驱动动画。[Scaffold] 组件会监听 extent 通知，并据此在底部面板向上滚动时为 [FloatingActionButton] 驱动相应的动画。

## 构造函数

### new

```dart
DraggableScrollableNotification({
  required double extent,
  required double minExtent,
  required double maxExtent,
  required double initialExtent,
  required BuildContext context,
  bool shouldCloseOnMinExtent = true,
})
```

创建一个通知，表示 [DraggableScrollableSheet] 的 extent 已发生变化。

所有参数均为必需项。[minExtent] 必须 >= 0。[maxExtent] 必须 <= 1.0。[extent] 必须介于 [minExtent] 和 [maxExtent] 之间。

## 实例属性

### context

触发此通知的组件的 build context。

例如，可用它来查找面板的渲染对象，以确定视口的尺寸。监听者只能在首次收到该通知时假定此 context 是有效的。

### extent

extent 的当前值，介于 [minExtent] 和 [maxExtent] 之间。

### initialExtent

[extent] 最初请求的值。

### maxExtent

[extent] 的最大值。

### minExtent

[extent] 的最小值，该值 >= 0。

### shouldCloseOnMinExtent

当触发此通知的组件被拖拽（或快速滑动）到 minExtent 时，是否应导致其父面板关闭。

如何正确读取和处理该值取决于父类。
