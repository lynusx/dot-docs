---
title: ImageFilterLayer
slug: ImageFilterLayer-class
---

A composite layer that applies an [ui.ImageFilter] to its children.

## 构造函数

### new

```dart
ImageFilterLayer({ui.ImageFilter? imageFilter, Offset offset})
```

Creates a layer that applies an [ui.ImageFilter] to its children.

The [imageFilter] property must be non-null before the compositing phase of the pipeline.

## 实例属性

### imageFilter
no setter
The image filter to apply to children.

The scene must be explicitly recomposited after this property is changed (as described at [Layer]).

