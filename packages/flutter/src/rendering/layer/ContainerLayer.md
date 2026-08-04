---
title: ContainerLayer
slug: ContainerLayer-class
---

A composited layer that has a list of children.

A [ContainerLayer] instance merely takes a list of children and inserts them into the composited rendering in order. There are subclasses of [ContainerLayer] which apply more elaborate effects in the process.

## 实例属性

### firstChild
no setter
The first composited layer in this layer's child list.

### hasChildren
no setter
Returns whether this layer has at least one child layer.

### lastChild
no setter
The last composited layer in this layer's child list.

## 实例方法

### addChildrenToScene

```dart
void addChildrenToScene(ui.SceneBuilder builder)
```

Uploads all of this layer's children to the engine.

This method is typically used by [addToScene] to insert the children into the scene. Subclasses of [ContainerLayer] typically override [addToScene] to apply effects to the scene using the [ui.SceneBuilder] API, then insert their children using [addChildrenToScene], then reverse the aforementioned effects before returning from [addToScene].

### append

```dart
void append(Layer child)
```

Adds the given layer to the end of this layer's child list.

### applyTransform

```dart
void applyTransform(Layer? child, Matrix4 transform)
```

Applies the transform that would be applied when compositing the given child to the given matrix.

Specifically, this should apply the transform that is applied to child's _origin_. When using [applyTransform] with a chain of layers, results will be unreliable unless the deepest layer in the chain collapses the `layerOffset` in [addToScene] to zero, meaning that it passes [Offset.zero] to its children, and bakes any incoming `layerOffset` into the [ui.SceneBuilder] as (for instance) a transform (which is then also included in the transformation applied by [applyTransform]).

For example, if [addToScene] applies the `layerOffset` and then passes [Offset.zero] to the children, then it should be included in the transform applied here, whereas if [addToScene] just passes the `layerOffset` to the child, then it should not be included in the transform applied here.

This method is only valid immediately after [addToScene] has been called, before any of the properties have been changed.

The default implementation does nothing, since [ContainerLayer], by default, composites its children at the origin of the [ContainerLayer] itself.

The `child` argument should generally not be null, since in principle a layer could transform each child independently. However, certain layers may explicitly allow null as a value, for example if they know that they transform all their children identically.

Used by [FollowerLayer] to transform its child to a [LeaderLayer]'s position.

### buildScene

```dart
ui.Scene buildScene(ui.SceneBuilder builder)
```

Consider this layer as the root and build a scene (a tree of layers) in the engine.

### depthFirstIterateChildren

```dart
List<Layer> depthFirstIterateChildren()
```

Returns the descendants of this layer in depth first order.

### redepthChild

```dart
void redepthChild(Layer child)
```

Adjust the [depth] of the given [child] to be greater than this node's own [depth].

Only call this method from overrides of [redepthChildren].

### removeAllChildren

```dart
void removeAllChildren()
```

Removes all of this layer's children from its child list.

