---
title: RenderSliverFloatingPersistentHeader
slug: RenderSliverFloatingPersistentHeader-class
---

A sliver with a [RenderBox] child which shrinks and scrolls like a [RenderSliverScrollingPersistentHeader], but immediately comes back when the user scrolls in the reverse direction.

See also:

- [RenderSliverFloatingPinnedPersistentHeader], which is similar but sticks to the start of the viewport rather than scrolling off.

## 构造函数

### new

```dart
RenderSliverFloatingPersistentHeader({
  RenderBox? child,
  TickerProvider? vsync,
  FloatingHeaderSnapConfiguration? snapConfiguration,
  OverScrollHeaderStretchConfiguration? stretchConfiguration,
  required PersistentHeaderShowOnScreenConfiguration?
  showOnScreenConfiguration,
})
```

Creates a sliver that shrinks when it hits the start of the viewport, then scrolls off, and comes back immediately when the user reverses the scroll direction.

## 实例属性

### showOnScreenConfiguration
{@macro flutter.rendering.PersistentHeaderShowOnScreenConfiguration}

If set to null, the persistent header will delegate the `showOnScreen` call to it's parent [RenderObject].

### snapConfiguration
Defines the parameters used to snap (animate) the floating header in and out of view.

If [snapConfiguration] is null then the floating header does not snap.

See also:

- [RenderSliverFloatingPersistentHeader.maybeStartSnapAnimation] and [RenderSliverFloatingPersistentHeader.maybeStopSnapAnimation], which start or stop the floating header's animation.
- [SliverAppBar], which creates a header that can be pinned, floating, and snapped into view via the corresponding parameters.

### vsync
no setter
A [TickerProvider] to use when animating the scroll position.

## 实例方法

### maybeStartSnapAnimation

```dart
void maybeStartSnapAnimation(ScrollDirection direction)
```

If the header isn't already fully exposed, then scroll it into view.

### maybeStopSnapAnimation

```dart
void maybeStopSnapAnimation(ScrollDirection direction)
```

If a header snap animation or a [showOnScreen] expand animation is underway then stop it.

### updateGeometry

```dart
double updateGeometry()
```

Updates [geometry], and returns the new value for [childMainAxisPosition].

This is used by [performLayout].

### updateScrollStartDirection

```dart
void updateScrollStartDirection(ScrollDirection direction)
```

Update the last known ScrollDirection when scrolling began.

