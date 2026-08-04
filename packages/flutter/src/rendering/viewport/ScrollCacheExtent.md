---
title: ScrollCacheExtent
slug: ScrollCacheExtent-class
---

The amount of additional content to display and lay out around the viewport.

The cache area is used to lay out slivers before they are visible on screen. Items that fall in this cache area are laid out even though they are not visible on screen. This allows the viewport to render them ahead of time, enabling a smoother scrolling experience as items scroll into view.

This class encapsulates both the value and the style of the cache extent. It allows the cache extent to be defined either as a fixed number of logical pixels using [ScrollCacheExtent.pixels] or as a multiplier of the viewport's main axis extent using [ScrollCacheExtent.viewport].

See also:

- [Viewport.scrollCacheExtent], which uses this class to define the cache area.

## 构造函数

### pixels

```dart
const ScrollCacheExtent.pixels(double pixels)
```

Creates a cache extent in logical pixels.

### viewport

```dart
const ScrollCacheExtent.viewport(double value)
```

Creates a cache extent as a multiplier of the viewport's main axis extent.

The main axis extent is the size of the viewport in its main axis. For example, for a vertically scrolling list, the main axis extent is the height of the viewport. If the viewport is 600 logical pixels tall, then `ScrollCacheExtent.viewport(2.0)` results in a cache extent of 1200 logical pixels.

## 实例属性

### style
no setter
Returns the style of the cache extent.

### value
no setter
Returns the raw value of the cache extent.

If [style] is [CacheExtentStyle.pixel], this is the number of pixels to cache.

If [style] is [CacheExtentStyle.viewport], this is the multiplier of the viewport's main axis extent to cache.

