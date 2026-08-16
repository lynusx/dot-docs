---
title: HoldScrollActivity
slug: HoldScrollActivity-class
---

一个不执行任何操作、但可以被释放以恢复正常空闲行为的滚动活动。

用于用户正在触摸 [Scrollable]、但该触摸尚未变为 [Drag] 的这段时间。

就 [ScrollNotification] 而言，该活动不构成滚动，也不会阻止用户与 [Scrollable] 的内容进行交互（这一点与拖动已开始或滚动动画正在进行时不同）。

## 构造函数

### new

```dart
HoldScrollActivity({
  required ScrollActivityDelegate delegate,
  VoidCallback? onHoldCanceled,
})
```

创建一个不执行任何操作的滚动活动。

## 实例属性

### onHoldCanceled

在调用 [dispose] 时被调用。
