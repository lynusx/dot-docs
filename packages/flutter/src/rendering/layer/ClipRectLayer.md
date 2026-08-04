---
title: ClipRectLayer
slug: ClipRectLayer-class
---

A composite layer that clips its children using a rectangle.

When debugging, setting [debugDisableClipLayers] to true will cause this layer to be skipped (directly replaced by its children). This can be helpful to track down the cause of performance problems.

## 构造函数

### new

```dart
ClipRectLayer({Rect? clipRect, Clip clipBehavior = Clip.hardEdge})
```

Creates a layer with a rectangular clip.

The [clipRect] argument must not be null before the compositing phase of the pipeline.

The [clipBehavior] argument must not be [Clip.none].

## 实例属性

### clipBehavior
no setter
{@template flutter.rendering.ClipRectLayer.clipBehavior}
Controls how to clip.

Must not be set to null or [Clip.none].
{@endtemplate}

Defaults to [Clip.hardEdge].

### clipRect
no setter
The rectangle to clip in the parent's coordinate system.

The scene must be explicitly recomposited after this property is changed (as described at [Layer]).

