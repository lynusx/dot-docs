---
title: ClipRSuperellipseLayer
slug: ClipRSuperellipseLayer-class
---

A composite layer that clips its children using a rounded superellipse.

When debugging, setting [debugDisableClipLayers] to true will cause this layer to be skipped (directly replaced by its children). This can be helpful to track down the cause of performance problems.

Hit tests are performed based on the bounding box of the rounded superellipse.

## 构造函数

### new

```dart
ClipRSuperellipseLayer({
  RSuperellipse? clipRSuperellipse,
  Clip clipBehavior = Clip.antiAlias,
})
```

Creates a layer with a rounded-rectangular clip.

The [clipRSuperellipse] and [clipBehavior] properties must be non-null before the compositing phase of the pipeline.

## 实例属性

### clipBehavior
no setter
{@macro flutter.rendering.ClipRectLayer.clipBehavior}

Defaults to [Clip.antiAlias].

### clipRSuperellipse
no setter
The rounded-rect to clip in the parent's coordinate system.

The scene must be explicitly recomposited after this property is changed (as described at [Layer]).

