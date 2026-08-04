---
title: TransformLayer
slug: TransformLayer-class
---

A composited layer that applies a given transformation matrix to its children.

This class inherits from [OffsetLayer] to make it one of the layers that can be used at the root of a [RenderObject] hierarchy.

## 构造函数

### new

```dart
TransformLayer({Matrix4? transform, Offset offset})
```

Creates a transform layer.

The [transform] and [offset] properties must be non-null before the compositing phase of the pipeline.

## 实例属性

### transform
no setter
The matrix to apply.

The scene must be explicitly recomposited after this property is changed (as described at [Layer]).

This transform is applied before [offset], if both are set.

The [transform] property must be non-null before the compositing phase of the pipeline.

