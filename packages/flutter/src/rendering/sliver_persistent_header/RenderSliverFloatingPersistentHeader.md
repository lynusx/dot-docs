---
title: RenderSliverFloatingPersistentHeader
slug: RenderSliverFloatingPersistentHeader-class
---

拥有一个 [RenderBox] 子组件的 sliver，其收缩和滚动方式与 [RenderSliverScrollingPersistentHeader] 相同，但当用户反向滚动时会立即恢复显示。

另请参阅：

- [RenderSliverFloatingPinnedPersistentHeader]，与此类似，但它会固定在视口起始位置而不是滚出视口。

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

创建一个 sliver，当它到达视口起始位置时收缩，随后滚出视口，并在用户反向滚动时立即恢复显示。

## 实例属性

### showOnScreenConfiguration

{@macro flutter.rendering.PersistentHeaderShowOnScreenConfiguration}

如果设置为 null，持久页眉会将 `showOnScreen` 调用委托给其父 [RenderObject]。

### snapConfiguration

定义用于将浮动页眉吸附（以动画方式）进入或离开视图的参数。

如果 [snapConfiguration] 为 null，则浮动页眉不会吸附。

另请参阅：

- [RenderSliverFloatingPersistentHeader.maybeStartSnapAnimation] 和 [RenderSliverFloatingPersistentHeader.maybeStopSnapAnimation]，用于开始或停止浮动页眉的动画。
- [SliverAppBar]，用于创建可通过相应参数实现固定、浮动及吸附进入视图的页眉。

### vsync

无 setter
在为滚动位置添加动画时使用的 [TickerProvider]。

## 实例方法

### maybeStartSnapAnimation

```dart
void maybeStartSnapAnimation(ScrollDirection direction)
```

如果页眉尚未完全显示，则将其滚动进入视图。

### maybeStopSnapAnimation

```dart
void maybeStopSnapAnimation(ScrollDirection direction)
```

如果页眉吸附动画或 [showOnScreen] 展开动画正在进行，则停止该动画。

### updateGeometry

```dart
double updateGeometry()
```

更新 [geometry]，并返回 [childMainAxisPosition] 的新值。

此方法由 [performLayout] 使用。

### updateScrollStartDirection

```dart
void updateScrollStartDirection(ScrollDirection direction)
```

在滚动开始时更新最近一次已知的 ScrollDirection。
