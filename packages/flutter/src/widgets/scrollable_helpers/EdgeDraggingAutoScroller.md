---
title: EdgeDraggingAutoScroller
slug: EdgeDraggingAutoScroller-class
---

An auto scroller that scrolls the [scrollable] if a drag gesture drags close to its edge.

The scroll velocity is controlled by the [velocityScalar]:

velocity = (distance of overscroll) * [velocityScalar].

## 构造函数

### new

```dart
EdgeDraggingAutoScroller(
  ScrollableState scrollable, {
  VoidCallback? onScrollViewScrolled,
  required double velocityScalar,
})
```

Creates a auto scroller that scrolls the [scrollable].

## 实例属性

### onScrollViewScrolled
Called when a scroll view is scrolled.

The scroll view may be scrolled multiple times in a row until the drag target no longer triggers the auto scroll. This callback will be called in between each scroll.

### scrollable
The [Scrollable] this auto scroller is scrolling.

### scrolling
no setter
Whether the auto scroll is in progress.

### velocityScalar
{@template flutter.widgets.EdgeDraggingAutoScroller.velocityScalar}
The velocity scalar per pixel over scroll.

It represents how the velocity scale with the over scroll distance. The auto-scroll velocity = (distance of overscroll) * velocityScalar.
{@endtemplate}

## 实例方法

### startAutoScrollIfNecessary

```dart
void startAutoScrollIfNecessary(Rect dragTarget)
```

Starts the auto scroll if the [dragTarget] is close to the edge.

The scroll starts to scroll the [scrollable] if the target rect is close to the edge of the [scrollable]; otherwise, it remains stationary.

If the scrollable is already scrolling, calling this method updates the previous dragTarget to the new value and continues scrolling if necessary.

If the [scrollable]'s [ScrollableState.resolvedPhysics] refuses user-driven scrolling (for example [NeverScrollableScrollPhysics]), no auto scroll is started and any in-flight auto scroll is stopped.

### stopAutoScroll

```dart
void stopAutoScroll()
```

Stop any ongoing auto scrolling.

