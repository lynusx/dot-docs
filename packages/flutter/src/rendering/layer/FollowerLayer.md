---
title: FollowerLayer
slug: FollowerLayer-class
---

A composited layer that applies a transformation matrix to its children such that they are positioned to match a [LeaderLayer].

If any of the ancestors of this layer have a degenerate matrix (e.g. scaling by zero), then the [FollowerLayer] will not be able to transform its child to the coordinate space of the [LeaderLayer].

A [linkedOffset] property can be provided to further offset the child layer from the leader layer, for example if the child is to follow the linked layer at a distance rather than directly overlapping it.

## 构造函数

### new

```dart
FollowerLayer({
  required LayerLink link,
  bool? showWhenUnlinked = true,
  Offset? unlinkedOffset = Offset.zero,
  Offset? linkedOffset = Offset.zero,
})
```

Creates a follower layer.

The [unlinkedOffset], [linkedOffset], and [showWhenUnlinked] properties must be non-null before the compositing phase of the pipeline.

## 实例属性

### alwaysNeedsAddToScene
override
no setter
{@template flutter.rendering.FollowerLayer.alwaysNeedsAddToScene}
This disables retained rendering.

A [FollowerLayer] copies changes from a [LeaderLayer] that could be anywhere in the Layer tree, and that leader layer could change without notifying the follower layer. Therefore we have to always call a follower layer's [addToScene]. In order to call follower layer's [addToScene], leader layer's [addToScene] must be called first so leader layer must also be considered as [alwaysNeedsAddToScene].
{@endtemplate}

### link
The link to the [LeaderLayer].

The same object should be provided to a [LeaderLayer] that is earlier in the layer tree. When this layer is composited, it will apply a transform that moves its children to match the position of the [LeaderLayer].

### linkedOffset
Offset from the origin of the leader layer to the origin of the child layers, used when the layer is linked to a [LeaderLayer].

The scene must be explicitly recomposited after this property is changed (as described at [Layer]).

The [linkedOffset] property must be non-null before the compositing phase of the pipeline.

See also:

- [unlinkedOffset], for when the layer is not linked.

### showWhenUnlinked
Whether to show the layer's contents when the [link] does not point to a [LeaderLayer].

When the layer is linked, children layers are positioned such that they have the same global position as the linked [LeaderLayer].

When the layer is not linked, then: if [showWhenUnlinked] is true, children are positioned as if the [FollowerLayer] was a [ContainerLayer]; if it is false, then children are hidden.

The [showWhenUnlinked] property must be non-null before the compositing phase of the pipeline.

### unlinkedOffset
Offset from parent in the parent's coordinate system, used when the layer is not linked to a [LeaderLayer].

The scene must be explicitly recomposited after this property is changed (as described at [Layer]).

The [unlinkedOffset] property must be non-null before the compositing phase of the pipeline.

See also:

- [linkedOffset], for when the layers are linked.

## 实例方法

### getLastTransform

```dart
Matrix4? getLastTransform()
```

The transform that was used during the last composition phase.

If the [link] was not linked to a [LeaderLayer], or if this layer has a degenerate matrix applied, then this will be null.

This method returns a new [Matrix4] instance each time it is invoked.

