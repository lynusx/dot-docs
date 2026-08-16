---
title: DismissUpdateDetails
slug: DismissUpdateDetails-class
---

[DismissUpdateCallback] 的详细信息。

另请参阅：

- [Dismissible.onUpdate]，用于接收此信息。

## 构造函数

### new

```dart
DismissUpdateDetails({
  DismissDirection direction = DismissDirection.horizontal,
  bool reached = false,
  bool previousReached = false,
  double progress = 0.0,
})
```

创建一个新的 [DismissUpdateDetails] 实例。

## 实例属性

### direction

可关闭组件（dismissible）被拖动的方向。

### previousReached

上一次调用此回调时是否已达到关闭阈值。

可以将其与 [DismissUpdateDetails.reached] 结合使用，从而捕捉到 [Dismissible] 被拖动越过阈值的那一刻。

### progress

可关闭组件相对于其父容器的偏移比例。

值为 0.0 表示处于正常位置，值为 1.0 表示子组件已完全移出父容器之外。

这可用于将屏幕上其他元素与可关闭组件的状态同步，例如用该值设置透明度，从而在组件被拖出屏幕时使其逐渐淡出。

### reached

当前是否已达到关闭阈值。
