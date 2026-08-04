---
title: PaintingContext
slug: PaintingContext-class
---

A place to paint.

Rather than holding a canvas directly, [RenderObject]s paint using a painting context. The painting context has a [Canvas], which receives the individual draw operations, and also has functions for painting child render objects.

When painting a child render object, the canvas held by the painting context can change because the draw operations issued before and after painting the child might be recorded in separate compositing layers. For this reason, do not hold a reference to the canvas across operations that might paint child render objects.

New [PaintingContext] objects are created automatically when using [PaintingContext.repaintCompositedChild] and [pushLayer].

## 构造函数

### new

```dart
PaintingContext(ContainerLayer _containerLayer, Rect estimatedBounds)
```

Creates a painting context.

Typically only called by [PaintingContext.repaintCompositedChild] and [pushLayer].

## 静态方法

### debugInstrumentRepaintCompositedChild

```dart
void debugInstrumentRepaintCompositedChild(
  RenderObject child, {
  bool debugAlsoPaintedParent = false,
  required PaintingContext customContext,
})
```

In debug mode, repaint the given render object using a custom painting context that can record the results of the painting operation in addition to performing the regular paint of the child.

See also:

- [repaintCompositedChild], for repainting a composited child without instrumentation.

### repaintCompositedChild

```dart
void repaintCompositedChild(
  RenderObject child, {
  bool debugAlsoPaintedParent = false,
})
```

Repaint the given render object.

The render object must be attached to a [PipelineOwner], must have a composited layer, and must be in need of painting. The render object's layer, if any, is re-used, along with any layers in the subtree that don't need to be repainted.

See also:

- [RenderObject.isRepaintBoundary], which determines if a [RenderObject] has a composited layer.

### updateLayerProperties

```dart
void updateLayerProperties(RenderObject child)
```

Update the composited layer of [child] without repainting its children.

The render object must be attached to a [PipelineOwner], must have a composited layer, and must be in need of a composited layer update but not in need of painting. The render object's layer is re-used, and none of its children are repaint or their layers updated.

See also:

- [RenderObject.isRepaintBoundary], which determines if a [RenderObject] has a composited layer.

## 实例属性

### canvas
override
no setter
The canvas on which to paint.

The current canvas can change whenever you paint a child using this context, which means it's fragile to hold a reference to the canvas returned by this getter.

### estimatedBounds
An estimate of the bounds within which the painting context's [canvas] will record painting commands. This can be useful for debugging.

The canvas will allow painting outside these bounds.

The [estimatedBounds] rectangle is in the [canvas] coordinate system.

### recorder
no setter
The recorder that is being used by this [PaintingContext] to record interactions with the [Canvas].

It's fragile to hold a reference to the recorder returned by this getter as it can change at any time.

## 实例方法

### addCompositionCallback

```dart
VoidCallback addCompositionCallback(CompositionCallback callback)
```

Adds a [CompositionCallback] for the current [ContainerLayer] used by this context.

Composition callbacks are called whenever the layer tree containing the current layer of this painting context gets composited, or when it gets detached and will not be rendered again. This happens regardless of whether the layer is added via retained rendering or not.

{@macro flutter.rendering.Layer.compositionCallbacks}

See also:
-  [Layer.addCompositionCallback].

### addLayer

```dart
void addLayer(Layer layer)
```

Adds a composited leaf layer to the recording.

After calling this function, the [canvas] property will change to refer to a new [Canvas] that draws on top of the given layer.

A [RenderObject] that uses this function is very likely to require its [RenderObject.alwaysNeedsCompositing] property to return true. That informs ancestor render objects that this render object will include a composited layer, which, for example, causes them to use composited clips.

See also:

- [pushLayer], for adding a layer and painting further contents within it.

### appendLayer

```dart
void appendLayer(Layer layer)
```

Adds a layer to the recording requiring that the recording is already stopped.

Do not call this function directly: call [addLayer] or [pushLayer] instead. This function is called internally when all layers not generated from the [canvas] are added.

Subclasses that need to customize how layers are added should override this method.

### createChildContext

```dart
PaintingContext createChildContext(
  ContainerLayer childLayer,
  Rect bounds,
)
```

Creates a painting context configured to paint into [childLayer].

The `bounds` are estimated paint bounds for debugging purposes.

### paintChild

```dart
void paintChild(RenderObject child, Offset offset)
```

Paint a child [RenderObject].

If the child has its own composited layer, the child will be composited into the layer subtree associated with this painting context. Otherwise, the child will be painted into the current PictureLayer for this context.

### pushClipPath

```dart
ClipPathLayer? pushClipPath(
  bool needsCompositing,
  Offset offset,
  Rect bounds,
  Path clipPath,
  PaintingContextCallback painter, {
  Clip clipBehavior = Clip.antiAlias,
  ClipPathLayer? oldLayer,
})
```

Clip further painting using a path.

{@macro flutter.rendering.PaintingContext.pushClipRect.needsCompositing}

{@macro flutter.rendering.PaintingContext.pushClipRect.offset}

The `bounds` argument is used to specify the region of the canvas (in the caller's coordinate system) into which `painter` will paint.

The `clipPath` argument specifies the [Path] (in the caller's coordinate system) to use to clip the painting done by `painter`. It should not include the `offset`.

The `painter` callback will be called while the `clipPath` is applied. It is called synchronously during the call to [pushClipPath].

The `clipBehavior` argument controls how the path is clipped.

{@macro flutter.rendering.PaintingContext.pushClipRect.oldLayer}

### pushClipRRect

```dart
ClipRRectLayer? pushClipRRect(
  bool needsCompositing,
  Offset offset,
  Rect bounds,
  RRect clipRRect,
  PaintingContextCallback painter, {
  Clip clipBehavior = Clip.antiAlias,
  ClipRRectLayer? oldLayer,
})
```

Clip further painting using a rounded rectangle.

{@macro flutter.rendering.PaintingContext.pushClipRect.needsCompositing}

{@macro flutter.rendering.PaintingContext.pushClipRect.offset}

The `bounds` argument is used to specify the region of the canvas (in the caller's coordinate system) into which `painter` will paint.

The `clipRRect` argument specifies the rounded-rectangle (in the caller's coordinate system) to use to clip the painting done by `painter`. It should not include the `offset`.

The `painter` callback will be called while the `clipRRect` is applied. It is called synchronously during the call to [pushClipRRect].

The `clipBehavior` argument controls how the rounded rectangle is clipped.

{@macro flutter.rendering.PaintingContext.pushClipRect.oldLayer}

### pushClipRSuperellipse

```dart
ClipRSuperellipseLayer? pushClipRSuperellipse(
  bool needsCompositing,
  Offset offset,
  Rect bounds,
  RSuperellipse clipRSuperellipse,
  PaintingContextCallback painter, {
  Clip clipBehavior = Clip.antiAlias,
  ClipRSuperellipseLayer? oldLayer,
})
```

Clip further painting using a rounded superellipse.

{@macro flutter.rendering.PaintingContext.pushClipRect.needsCompositing}

{@macro flutter.rendering.PaintingContext.pushClipRect.offset}

The `bounds` argument is used to specify the region of the canvas (in the caller's coordinate system) into which `painter` will paint.

The `clipRSuperellipse` argument specifies the rounded-superellipse (in the caller's coordinate system) to use to clip the painting done by `painter`. It should not include the `offset`.

The `painter` callback will be called while the `clipRSuperellipse` is applied. It is called synchronously during the call to [pushClipRSuperellipse].

The `clipBehavior` argument controls how the rounded rectangle is clipped.

Hit tests are performed based on the bounding box of the [RSuperellipse].

{@macro flutter.rendering.PaintingContext.pushClipRect.oldLayer}

### pushClipRect

```dart
ClipRectLayer? pushClipRect(
  bool needsCompositing,
  Offset offset,
  Rect clipRect,
  PaintingContextCallback painter, {
  Clip clipBehavior = Clip.hardEdge,
  ClipRectLayer? oldLayer,
})
```

Clip further painting using a rectangle.

{@template flutter.rendering.PaintingContext.pushClipRect.needsCompositing}
The `needsCompositing` argument specifies whether the child needs compositing. Typically this matches the value of [RenderObject.needsCompositing] for the caller. If false, this method returns null, indicating that a layer is no longer necessary. If a render object calling this method stores the `oldLayer` in its [RenderObject.layer] field, it should set that field to null.

When `needsCompositing` is false, this method will use a more efficient way to apply the layer effect than actually creating a layer.
{@endtemplate}

{@template flutter.rendering.PaintingContext.pushClipRect.offset}
The `offset` argument is the offset from the origin of the canvas' coordinate system to the origin of the caller's coordinate system.
{@endtemplate}

The `clipRect` is the rectangle (in the caller's coordinate system) to use to clip the painting done by [painter]. It should not include the `offset`.

The `painter` callback will be called while the `clipRect` is applied. It is called synchronously during the call to [pushClipRect].

The `clipBehavior` argument controls how the rectangle is clipped.

{@template flutter.rendering.PaintingContext.pushClipRect.oldLayer}
For the `oldLayer` argument, specify the layer created in the previous frame. This gives the engine more information for performance optimizations. Typically this is the value of [RenderObject.layer] that a render object creates once, then reuses for all subsequent frames until a layer is no longer needed (e.g. the render object no longer needs compositing) or until the render object changes the type of the layer (e.g. from opacity layer to a clip rect layer).
{@endtemplate}

### pushColorFilter

```dart
ColorFilterLayer pushColorFilter(
  Offset offset,
  ColorFilter colorFilter,
  PaintingContextCallback painter, {
  ColorFilterLayer? oldLayer,
})
```

Blend further painting with a color filter.

{@macro flutter.rendering.PaintingContext.pushLayer.offset}

The `colorFilter` argument is the [ColorFilter] value to use when blending the painting done by `painter`.

The `painter` callback will be called while the `colorFilter` is applied. It is called synchronously during the call to [pushColorFilter].

{@macro flutter.rendering.PaintingContext.pushClipRect.oldLayer}

A [RenderObject] that uses this function is very likely to require its [RenderObject.alwaysNeedsCompositing] property to return true. That informs ancestor render objects that this render object will include a composited layer, which, for example, causes them to use composited clips.

### pushLayer

```dart
void pushLayer(
  ContainerLayer childLayer,
  PaintingContextCallback painter,
  Offset offset, {
  Rect? childPaintBounds,
})
```

Appends the given layer to the recording, and calls the `painter` callback with that layer, providing the `childPaintBounds` as the estimated paint bounds of the child. The `childPaintBounds` can be used for debugging but have no effect on painting.

The given layer must be an unattached orphan. (Providing a newly created object, rather than reusing an existing layer, satisfies that requirement.)

{@template flutter.rendering.PaintingContext.pushLayer.offset}
The `offset` is the offset to pass to the `painter`. In particular, it is not an offset applied to the layer itself. Layers conceptually by default have no position or size, though they can transform their contents. For example, an [OffsetLayer] applies an offset to its children.
{@endtemplate}

If the `childPaintBounds` are not specified then the current layer's paint bounds are used. This is appropriate if the child layer does not apply any transformation or clipping to its contents. The `childPaintBounds`, if specified, must be in the coordinate system of the new layer (i.e. as seen by its children after it applies whatever transform to its contents), and should not go outside the current layer's paint bounds.

See also:

- [addLayer], for pushing a layer without painting further contents within it.

### pushOpacity

```dart
OpacityLayer pushOpacity(
  Offset offset,
  int alpha,
  PaintingContextCallback painter, {
  OpacityLayer? oldLayer,
})
```

Blend further painting with an alpha value.

The `offset` argument indicates an offset to apply to all the children (the rendering created by `painter`).

The `alpha` argument is the alpha value to use when blending the painting done by `painter`. An alpha value of 0 means the painting is fully transparent and an alpha value of 255 means the painting is fully opaque.

The `painter` callback will be called while the `alpha` is applied. It is called synchronously during the call to [pushOpacity].

{@macro flutter.rendering.PaintingContext.pushClipRect.oldLayer}

A [RenderObject] that uses this function is very likely to require its [RenderObject.alwaysNeedsCompositing] property to return true. That informs ancestor render objects that this render object will include a composited layer, which, for example, causes them to use composited clips.

### pushTransform

```dart
TransformLayer? pushTransform(
  bool needsCompositing,
  Offset offset,
  Matrix4 transform,
  PaintingContextCallback painter, {
  TransformLayer? oldLayer,
})
```

Transform further painting using a matrix.

{@macro flutter.rendering.PaintingContext.pushClipRect.needsCompositing}

The `offset` argument is the offset to pass to `painter` and the offset to the origin used by `transform`.

The `transform` argument is the [Matrix4] with which to transform the coordinate system while calling `painter`. It should not include `offset`. It is applied effectively after applying `offset`.

The `painter` callback will be called while the `transform` is applied. It is called synchronously during the call to [pushTransform].

{@macro flutter.rendering.PaintingContext.pushClipRect.oldLayer}

### setIsComplexHint

```dart
void setIsComplexHint()
```

Hints that the painting in the current layer is complex and would benefit from caching.

If this hint is not set, the compositor will apply its own heuristics to decide whether the current layer is complex enough to benefit from caching.

Calling this ensures a [Canvas] is available. Only draw calls on the current canvas will be hinted; the hint is not propagated to new canvases created after a new layer is added to the painting context (e.g. with [addLayer] or [pushLayer]).

### setWillChangeHint

```dart
void setWillChangeHint()
```

Hints that the painting in the current layer is likely to change next frame.

This hint tells the compositor not to cache the current layer because the cache will not be used in the future. If this hint is not set, the compositor will apply its own heuristics to decide whether the current layer is likely to be reused in the future.

Calling this ensures a [Canvas] is available. Only draw calls on the current canvas will be hinted; the hint is not propagated to new canvases created after a new layer is added to the painting context (e.g. with [addLayer] or [pushLayer]).

### stopRecordingIfNeeded

```dart
void stopRecordingIfNeeded()
```

Stop recording to a canvas if recording has started.

Do not call this function directly: functions in this class will call this method as needed. This function is called internally to ensure that recording is stopped before adding layers or finalizing the results of a paint.

Subclasses that need to customize how recording to a canvas is performed should override this method to save the results of the custom canvas recordings.

