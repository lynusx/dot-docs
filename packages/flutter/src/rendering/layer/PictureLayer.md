---
title: PictureLayer
slug: PictureLayer-class
---

A composited layer containing a [ui.Picture].

Picture layers are always leaves in the layer tree. They are also responsible for disposing of the [ui.Picture] object they hold. This is typically done when their parent and all [RenderObject]s that participated in painting the picture have been disposed.

## 构造函数

### new

```dart
PictureLayer(Rect canvasBounds)
```

Creates a leaf layer for the layer tree.

## 实例属性

### canvasBounds
The bounds that were used for the canvas that drew this layer's [picture].

This is purely advisory. It is included in the information dumped with [debugDumpLayerTree] (which can be triggered by pressing "L" when using "flutter run" at the console), which can help debug why certain drawing commands are being culled.

### isComplexHint
no setter
Hints that the painting in this layer is complex and would benefit from caching.

If this hint is not set, the compositor will apply its own heuristics to decide whether the this layer is complex enough to benefit from caching.

The scene must be explicitly recomposited after this property is changed (as described at [Layer]).

### picture
no setter
The picture recorded for this layer.

The picture's coordinate system matches this layer's coordinate system.

The scene must be explicitly recomposited after this property is changed (as described at [Layer]).

### willChangeHint
no setter
Hints that the painting in this layer is likely to change next frame.

This hint tells the compositor not to cache this layer because the cache will not be used in the future. If this hint is not set, the compositor will apply its own heuristics to decide whether this layer is likely to be reused in the future.

The scene must be explicitly recomposited after this property is changed (as described at [Layer]).

