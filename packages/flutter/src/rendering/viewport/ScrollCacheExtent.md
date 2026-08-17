---
title: ScrollCacheExtent
slug: ScrollCacheExtent-class
---

在视口周围显示和布局的额外内容量。

缓存区域用于在 Sliver 于屏幕上可见之前对其进行布局。落在此缓存区域内的项即使在屏幕上不可见，也会被布局。这使视口能够提前渲染这些内容，从而在项滚动进入视图时带来更流畅的滚动体验。

此类封装了缓存范围的值和样式。它允许将缓存范围定义为固定数量的逻辑像素（使用 [ScrollCacheExtent.pixels]），或定义为视口主轴范围的倍数（使用 [ScrollCacheExtent.viewport]）。

另请参阅：

- [Viewport.scrollCacheExtent]，使用此类来定义缓存区域。

## 构造函数

### pixels

```dart
const ScrollCacheExtent.pixels(double pixels)
```

以逻辑像素创建一个缓存范围。

### viewport

```dart
const ScrollCacheExtent.viewport(double value)
```

以视口主轴范围的倍数创建一个缓存范围。

主轴范围是视口在其主轴上的尺寸。举例来说，对于纵向滚动的列表，主轴范围就是视口的高度。如果视口高 600 个逻辑像素，那么 `ScrollCacheExtent.viewport(2.0)` 会得到 1200 个逻辑像素的缓存范围。

## 实例属性

### style

无设置器
返回缓存范围的样式。

### value

无设置器
返回缓存范围的原始值。

如果 [style] 为 [CacheExtentStyle.pixel]，则此值为要缓存的像素数。

如果 [style] 为 [CacheExtentStyle.viewport]，则此值为要缓存的视口主轴范围的倍数。
