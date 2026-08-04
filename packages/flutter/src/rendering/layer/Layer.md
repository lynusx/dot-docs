---
title: Layer
slug: Layer-class
---

A composited layer.

During painting, the render tree generates a tree of composited layers that are uploaded into the engine and displayed by the compositor. This class is the base class for all composited layers.

Most layers can have their properties mutated, and layers can be moved to different parents. The scene must be explicitly recomposited after such changes are made; the layer tree does not maintain its own dirty state.

To composite the tree, create a [ui.SceneBuilder] object using [RendererBinding.createSceneBuilder], pass it to the root [Layer] object's [addToScene] method, and then call [ui.SceneBuilder.build] to obtain a [ui.Scene]. A [ui.Scene] can then be painted using [ui.FlutterView.render].

## Memory

Layers retain resources between frames to speed up rendering. A layer will retain these resources until all [LayerHandle]s referring to the layer have nulled out their references.

Layers must not be used after disposal. If a RenderObject needs to maintain a layer for later usage, it must create a handle to that layer. This is handled automatically for the [RenderObject.layer] property, but additional layers must use their own [LayerHandle].

{@tool snippet}

This [RenderObject] is a repaint boundary that pushes an additional [ClipRectLayer].

```dart
class ClippingRenderObject extends RenderBox {
  final LayerHandle<ClipRectLayer> _clipRectLayer = LayerHandle<ClipRectLayer>();

  @override
  bool get isRepaintBoundary => true; // The [layer] property will be used.

  @override
  void paint(PaintingContext context, Offset offset) {
    _clipRectLayer.layer = context.pushClipRect(
      needsCompositing,
      offset,
      Offset.zero & size,
      super.paint,
      oldLayer: _clipRectLayer.layer,
    );
  }

  @override
  void dispose() {
    _clipRectLayer.layer = null;
    super.dispose();
  }
}
```
{@end-tool}
See also:

- [RenderView.compositeFrame], which implements this recomposition protocol for painting [RenderObject] trees on the display.

## 构造函数

### new

```dart
Layer()
```

Creates an instance of Layer.

## 实例属性

### alwaysNeedsAddToScene
no setter
Subclasses may override this to true to disable retained rendering.

### attached
no setter
Whether the layer tree containing this layer is attached to an owner.

This becomes true during the call to [attach].

This becomes false during the call to [detach].

### debugCreator
The object responsible for creating this layer.

Defaults to the value of [RenderObject.debugCreator] for the render object that created this layer. Used in debug messages.

### debugDisposed
no setter
If asserts are enabled, returns whether [dispose] has been called since the last time any retained resources were created.

Throws an exception if asserts are disabled.

### debugHandleCount
no setter
Returns the number of objects holding a [LayerHandle] to this layer.

This method throws if asserts are disabled.

### debugSubtreeNeedsAddToScene
no setter
Whether this or any descendant layer in the subtree needs [addToScene].

This is for debug and test purpose only. It only becomes valid after calling [updateSubtreeNeedsAddToScene].

### depth
no setter
The depth of this layer in the layer tree.

The depth of nodes in a tree monotonically increases as you traverse down the tree.  There's no guarantee regarding depth between siblings.

The depth is used to ensure that nodes are processed in depth order.

### engineLayer
no setter
Stores the engine layer created for this layer in order to reuse engine resources across frames for better app performance.

This value may be passed to [ui.SceneBuilder.addRetained] to communicate to the engine that nothing in this layer or any of its descendants changed. The native engine could, for example, reuse the texture rendered in a previous frame. The web engine could, for example, reuse the HTML DOM nodes created for a previous frame.

This value may be passed as `oldLayer` argument to a "push" method to communicate to the engine that a layer is updating a previously rendered layer. The web engine could, for example, update the properties of previously rendered HTML DOM nodes rather than creating new nodes.

### engineLayer
Sets the engine layer used to render this layer.

Typically this field is set to the value returned by [addToScene], which in turn returns the engine layer produced by one of [ui.SceneBuilder]'s "push" methods, such as [ui.SceneBuilder.pushOpacity].

### nextSibling
no setter
This layer's next sibling in the parent layer's child list.

### owner
no setter
The owner for this layer (null if unattached).

The entire layer tree that this layer belongs to will have the same owner.

Typically the owner is a [RenderView].

### parent
no setter
This layer's parent in the layer tree.

The [parent] of the root node in the layer tree is null.

Only subclasses of [ContainerLayer] can have children in the layer tree. All other layer classes are used for leaves in the layer tree.

### previousSibling
no setter
This layer's previous sibling in the parent layer's child list.

### subtreeHasCompositionCallbacks
no setter
Whether the subtree rooted at this layer has any composition callback observers.

This only evaluates to true if the subtree rooted at this node has observers. For example, it may evaluate to true on a parent node but false on a child if the parent has observers but the child does not.

See also:

- [Layer.addCompositionCallback].

## 实例方法

### addCompositionCallback

```dart
VoidCallback addCompositionCallback(CompositionCallback callback)
```

Adds a callback for when the layer tree that this layer is part of gets composited, or when it is detached and will not be rendered again.

This callback will fire even if an ancestor layer is added with retained rendering, meaning that it will fire even if this layer gets added to the scene via some call to [ui.SceneBuilder.addRetained] on one of its ancestor layers.

The callback receives a reference to this layer. The recipient must not mutate the layer during the scope of the callback, but may traverse the tree to find information about the current transform or clip. The layer may not be [attached] anymore in this state, but even if it is detached it may still have an also detached parent it can visit.

If new callbacks are added or removed within the [callback], the new callbacks will fire (or stop firing) on the _next_ compositing event.

{@template flutter.rendering.Layer.compositionCallbacks}
Composition callbacks are useful in place of pushing a layer that would otherwise try to observe the layer tree without actually affecting compositing. For example, a composition callback may be used to observe the total transform and clip of the current container layer to determine whether a render object drawn into it is visible or not.

Calling the returned callback will remove [callback] from the composition callbacks.
{@endtemplate}

### addToScene

```dart
void addToScene(ui.SceneBuilder builder)
```

Override this method to upload this layer to the engine.

### attach

```dart
void attach(covariant Object owner)
```

Mark this layer as attached to the given owner.

Typically called only from the [parent]'s [attach] method, and by the [owner] to mark the root of a tree as attached.

Subclasses with children should override this method to [attach] all their children to the same [owner] after calling the inherited method, as in `super.attach(owner)`.

### debugMarkClean

```dart
void debugMarkClean()
```

Mark that this layer is in sync with engine.

This is for debugging and testing purposes only. In release builds this method has no effect.

### describeClipBounds

```dart
Rect? describeClipBounds()
```

Describes the clip that would be applied to contents of this layer, if any.

### detach

```dart
void detach()
```

Mark this layer as detached from its owner.

Typically called only from the [parent]'s [detach], and by the [owner] to mark the root of a tree as detached.

Subclasses with children should override this method to [detach] all their children after calling the inherited method, as in `super.detach()`.

### dispose

```dart
void dispose()
```

Clears any retained resources that this layer holds.

This method must dispose resources such as [ui.EngineLayer] and [ui.Picture] objects. The layer is still usable after this call, but any graphics related resources it holds will need to be recreated.

This method _only_ disposes resources for this layer. For example, if it is a [ContainerLayer], it does not dispose resources of any children. However, [ContainerLayer]s do remove any children they have when this method is called, and if this layer was the last holder of a removed child handle, the child may recursively clean up its resources.

This method automatically gets called when all outstanding [LayerHandle]s are disposed. [LayerHandle] objects are typically held by the [parent] layer of this layer and any [RenderObject]s that participated in creating it.

After calling this method, the object is unusable.

### find

```dart
S? find(Offset localPosition)
```

Search this layer and its subtree for the first annotation of type `S` under the point described by `localPosition`.

Returns null if no matching annotations are found.

By default this method calls [findAnnotations] with `onlyFirst: true` and returns the annotation of the first result. Prefer overriding [findAnnotations] instead of this method, because during an annotation search, only [findAnnotations] is recursively called, while custom behavior in this method is ignored.

## About layer annotations

{@macro flutter.rendering.Layer.findAnnotations.aboutAnnotations}

See also:

- [findAllAnnotations], which is similar but returns all annotations found at the given position.
- [AnnotatedRegionLayer], for placing values in the layer tree.

### findAllAnnotations

```dart
AnnotationResult<S> findAllAnnotations(Offset localPosition)
```

Search this layer and its subtree for all annotations of type `S` under the point described by `localPosition`.

Returns a result with empty entries if no matching annotations are found.

By default this method calls [findAnnotations] with `onlyFirst: false` and returns the annotations of its result. Prefer overriding [findAnnotations] instead of this method, because during an annotation search, only [findAnnotations] is recursively called, while custom behavior in this method is ignored.

## About layer annotations

{@macro flutter.rendering.Layer.findAnnotations.aboutAnnotations}

See also:

- [find], which is similar but returns the first annotation found at the given position.
- [AnnotatedRegionLayer], for placing values in the layer tree.

### findAnnotations

```dart
bool findAnnotations(
  AnnotationResult<S> result,
  Offset localPosition, {
  required bool onlyFirst,
})
```

Search this layer and its subtree for annotations of type `S` at the location described by `localPosition`.

This method is called by the default implementation of [find] and [findAllAnnotations]. Override this method to customize how the layer should search for annotations, or if the layer has its own annotations to add.

The default implementation always returns `false`, which means neither the layer nor its children has annotations, and the annotation search is not absorbed either (see below for explanation).

## About layer annotations

{@template flutter.rendering.Layer.findAnnotations.aboutAnnotations}
An annotation is an optional object of any type that can be carried with a layer. An annotation can be found at a location as long as the owner layer contains the location and is walked to.

The annotations are searched by first visiting each child recursively, then this layer, resulting in an order from visually front to back. Annotations must meet the given restrictions, such as type and position.

The common way for a value to be found here is by pushing an [AnnotatedRegionLayer] into the layer tree, or by adding the desired annotation by overriding [findAnnotations].
{@endtemplate}

## Parameters and return value

The [result] parameter is where the method outputs the resulting annotations. New annotations found during the walk are added to the tail.

The [onlyFirst] parameter indicates that, if true, the search will stop when it finds the first qualified annotation; otherwise, it will walk the entire subtree.

The return value indicates the opacity of this layer and its subtree at this position. If it returns true, then this layer's parent should skip the children behind this layer. In other words, it is opaque to this type of annotation and has absorbed the search so that its siblings behind it are not aware of the search. If the return value is false, then the parent might continue with other siblings.

The return value does not affect whether the parent adds its own annotations; in other words, if a layer is supposed to add an annotation, it will always add it even if its children are opaque to this type of annotation. However, the opacity that the parents return might be affected by their children, hence making all of its ancestors opaque to this type of annotation.

### markNeedsAddToScene

```dart
void markNeedsAddToScene()
```

Mark that this layer has changed and [addToScene] needs to be called.

### redepthChildren

```dart
void redepthChildren()
```

Adjust the [depth] of this node's children, if any.

Override this method in subclasses with child nodes to call [ContainerLayer.redepthChild] for each child. Do not call this method directly.

### remove

```dart
void remove()
```

Removes this layer from its parent layer's child list.

This has no effect if the layer's parent is already null.

### supportsRasterization

```dart
bool supportsRasterization()
```

Whether or not this layer, or any child layers, can be rasterized with [ui.Scene.toImage] or [ui.Scene.toImageSync].

If `false`, calling the above methods may yield an image which is incomplete.

This value may change throughout the lifetime of the object, as the child layers themselves are added or removed.

### updateSubtreeNeedsAddToScene

```dart
void updateSubtreeNeedsAddToScene()
```

Traverses the layer subtree starting from this layer and determines whether it needs [addToScene].

A layer needs [addToScene] if any of the following is true:

- [alwaysNeedsAddToScene] is true.
- [markNeedsAddToScene] has been called.
- Any of its descendants need [addToScene].

[ContainerLayer] overrides this method to recursively call it on its children.

