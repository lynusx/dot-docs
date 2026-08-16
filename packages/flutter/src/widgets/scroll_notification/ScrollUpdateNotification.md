---
title: ScrollUpdateNotification
slug: ScrollUpdateNotification-class
---

一个通知：某个 [Scrollable] 组件已改变其滚动位置。

另请参阅：

- [OverscrollNotification]，表示某个 [Scrollable] 组件没有改变其滚动位置，因为该改变会导致滚动位置超出其滚动边界。
- [ScrollNotification]，描述该通知的生命周期。

## 构造函数

### new

```dart
ScrollUpdateNotification({
  required ScrollMetrics metrics,
  required BuildContext? context,
  DragUpdateDetails? dragDetails,
  double? scrollDelta,
  int? depth,
})
```

创建一个通知：某个 [Scrollable] 组件已改变其滚动位置。

## 实例属性

### dragDetails

如果该 [Scrollable] 是因为拖动而改变了滚动位置，此为该次拖动更新的详细信息。

否则为 null。

### scrollDelta

该 [Scrollable] 被滚动的距离，以逻辑像素为单位。
