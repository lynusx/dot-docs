---
title: LeaderLayer
slug: LeaderLayer-class
---

A composited layer that can be followed by a [FollowerLayer].

This layer collapses the accumulated offset into a transform and passes [Offset.zero] to its child layers in the [addToScene]/[addChildrenToScene] methods, so that [applyTransform] will work reliably.

## 构造函数

### new

```dart
LeaderLayer({required LayerLink link, Offset offset = Offset.zero})
```

Creates a leader layer.

The [link] property must not have been provided to any other [LeaderLayer] layers that are [attached] to the layer tree at the same time.

The [offset] property must be non-null before the compositing phase of the pipeline.

## 实例属性

### link
no setter
The object with which this layer should register.

The link will be established when this layer is [attach]ed, and will be cleared when this layer is [detach]ed.

### offset
no setter
Offset from parent in the parent's coordinate system.

The scene must be explicitly recomposited after this property is changed (as described at [Layer]).

The [offset] property must be non-null before the compositing phase of the pipeline.

## 实例方法

### applyTransform

```dart
void applyTransform(Layer? child, Matrix4 transform)
```

override
Applies the transform that would be applied when compositing the given child to the given matrix.

See [ContainerLayer.applyTransform] for details.

The `child` argument may be null, as the same transform is applied to all children.

