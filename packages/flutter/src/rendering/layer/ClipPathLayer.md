---
title: ClipPathLayer
slug: ClipPathLayer-class
---

A composite layer that clips its children using a path.

When debugging, setting [debugDisableClipLayers] to true will cause this layer to be skipped (directly replaced by its children). This can be helpful to track down the cause of performance problems.

## 构造函数

### new

```dart
ClipPathLayer({Path? clipPath, Clip clipBehavior = Clip.antiAlias})
```

Creates a layer with a path-based clip.

The [clipPath] and [clipBehavior] properties must be non-null before the compositing phase of the pipeline.

## 实例属性

### clipBehavior
no setter
{@macro flutter.rendering.ClipRectLayer.clipBehavior}

Defaults to [Clip.antiAlias].

### clipPath
no setter
The path to clip in the parent's coordinate system.

The scene must be explicitly recomposited after this property is changed (as described at [Layer]).

