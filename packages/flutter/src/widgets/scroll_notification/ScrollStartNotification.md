---
title: ScrollStartNotification
slug: ScrollStartNotification-class
---

一个通知：某个 [Scrollable] 组件已开始滚动。

另请参阅：

- [ScrollEndNotification]，表示滚动已经停止。
- [ScrollNotification]，描述该通知的生命周期。

## 构造函数

### new

```dart
ScrollStartNotification({
  required ScrollMetrics metrics,
  required BuildContext? context,
  DragStartDetails? dragDetails,
})
```

创建一个通知：某个 [Scrollable] 组件已开始滚动。

## 实例属性

### dragDetails

如果该 [Scrollable] 是因为拖动开始而开始滚动，此为该次拖动开始的详细信息。

否则为 null。
