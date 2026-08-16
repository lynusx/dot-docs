---
title: EdgeDraggingAutoScroller
slug: EdgeDraggingAutoScroller-class
---

一种自动滚动器，当拖动手势靠近 [scrollable] 边缘时会使其滚动。

滚动速度由 [velocityScalar] 控制：

速度 = (过量滚动的距离) * [velocityScalar]。

## 构造函数

### new

```dart
EdgeDraggingAutoScroller(
  ScrollableState scrollable, {
  VoidCallback? onScrollViewScrolled,
  required double velocityScalar,
})
```

创建一个用于滚动 [scrollable] 的自动滚动器。

## 实例属性

### onScrollViewScrolled

当滚动视图发生滚动时调用。

在拖动目标不再触发自动滚动之前，滚动视图可能会被连续滚动多次。在每次滚动之间都会调用该回调。

### scrollable

该自动滚动器正在滚动的 [Scrollable]。

### scrolling

无 setter
自动滚动是否正在进行。

### velocityScalar

{@template flutter.widgets.EdgeDraggingAutoScroller.velocityScalar}
每像素过量滚动对应的速度标量。

它表示速度与过量滚动距离的比例关系。自动滚动速度 = (过量滚动的距离) * velocityScalar。
{@endtemplate}

## 实例方法

### startAutoScrollIfNecessary

```dart
void startAutoScrollIfNecessary(Rect dragTarget)
```

如果 [dragTarget] 靠近边缘，则启动自动滚动。

如果目标矩形靠近 [scrollable] 的边缘，滚动就会开始滚动该 [scrollable]；否则会保持静止。

如果该可滚动组件已经在滚动，调用此方法会将之前的 dragTarget 更新为新值，并在需要时继续滚动。

如果 [scrollable] 的 [ScrollableState.resolvedPhysics] 拒绝用户驱动的滚动（例如 [NeverScrollableScrollPhysics]），则不会启动自动滚动，并且任何正在进行的自动滚动都会停止。

### stopAutoScroll

```dart
void stopAutoScroll()
```

停止任何正在进行的自动滚动。
