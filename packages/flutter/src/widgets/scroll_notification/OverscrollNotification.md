---
title: OverscrollNotification
slug: OverscrollNotification-class
---

一个通知：某个 [Scrollable] 组件没有改变其滚动位置，因为该改变会导致滚动位置超出其滚动边界。

另请参阅：

- [ScrollUpdateNotification]，表示某个 [Scrollable] 组件已改变其滚动位置。
- [ScrollNotification]，描述该通知的生命周期。

## 构造函数

### new

```dart
OverscrollNotification({
  required ScrollMetrics metrics,
  required BuildContext? context,
  DragUpdateDetails? dragDetails,
  required double overscroll,
  double velocity = 0.0,
})
```

创建一个通知：某个 [Scrollable] 组件的滚动位置改变到了其滚动边界之外。

## 实例属性

### dragDetails

如果该 [Scrollable] 是因为拖动而发生过滚动，此为该次拖动更新的详细信息。

否则为 null。

### overscroll

该 [Scrollable] 避免滚动的逻辑像素数。

在“起始”一侧发生过滚动时该值为负，在“末尾”一侧发生过滚动时该值为正。

### velocity

发生此次过滚动时 [ScrollPosition] 变化的速度。

对于由触摸驱动的过滚动，该值通常为 0.0；对于由 [BallisticScrollActivity] 或 [DrivenScrollActivity] 引发的过滚动，该值为正。
