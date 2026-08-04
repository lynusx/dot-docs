---
title: PerformanceOverlayLayer
slug: PerformanceOverlayLayer-class
---

A layer that indicates to the compositor that it should display certain performance statistics within it.

Performance overlay layers are always leaves in the layer tree.

## 构造函数

### new

```dart
PerformanceOverlayLayer({
  required Rect overlayRect,
  required int optionsMask,
})
```

Creates a layer that displays a performance overlay.

## 实例属性

### optionsMask
The mask is created by shifting 1 by the index of the specific [PerformanceOverlayOption] to enable.

### overlayRect
no setter
The rectangle in this layer's coordinate system that the overlay should occupy.

The scene must be explicitly recomposited after this property is changed (as described at [Layer]).

