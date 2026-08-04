---
title: OpacityLayer
slug: OpacityLayer-class
---

A composited layer that makes its children partially transparent.

When debugging, setting [debugDisableOpacityLayers] to true will cause this layer to be skipped (directly replaced by its children). This can be helpful to track down the cause of performance problems.

Try to avoid an [OpacityLayer] with no children. Remove that layer if possible to save some tree walks.

## 构造函数

### new

```dart
OpacityLayer({int? alpha, Offset offset})
```

Creates an opacity layer.

The [alpha] property must be non-null before the compositing phase of the pipeline.

## 实例属性

### alpha
no setter
The amount to multiply into the alpha channel.

The opacity is expressed as an integer from 0 to 255, where 0 is fully transparent and 255 is fully opaque.

The scene must be explicitly recomposited after this property is changed (as described at [Layer]).

