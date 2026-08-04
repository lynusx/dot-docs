---
title: RenderObject
slug: RenderObject-class
---

An object in the render tree.

The [RenderObject] class hierarchy is the core of the rendering library's reason for being.

{@youtube 560 315 https://www.youtube.com/watch?v=zmbmrw07qBc}

[RenderObject]s have a [parent], and have a slot called [parentData] in which the parent [RenderObject] can store child-specific data, for example, the child position. The [RenderObject] class also implements the basic layout and paint protocols.

The [RenderObject] class, however, does not define a child model (e.g. whether a node has zero, one, or more children). It also doesn't define a coordinate system (e.g. whether children are positioned in Cartesian coordinates, in polar coordinates, etc) or a specific layout protocol (e.g. whether the layout is width-in-height-out, or constraint-in-size-out, or whether the parent sets the size and position of the child before or after the child lays out, etc; or indeed whether the children are allowed to read their parent's [parentData] slot).

The [RenderBox] subclass introduces the opinion that the layout system uses Cartesian coordinates.

## Lifecycle

A [RenderObject] must [dispose] when it is no longer needed. The creator of the object is responsible for disposing of it. Typically, the creator is a [RenderObjectElement], and that element will dispose the object it creates when it is unmounted.

[RenderObject]s are responsible for cleaning up any expensive resources they hold when [dispose] is called, such as [Picture] or [Image] objects. This includes any [Layer]s that the render object has directly created. The base implementation of dispose will nullify the [layer] property. Subclasses must also nullify any other layer(s) it directly creates.

## Writing a RenderObject subclass

In most cases, subclassing [RenderObject] itself is overkill, and [RenderBox] would be a better starting point. However, if a render object doesn't want to use a Cartesian coordinate system, then it should indeed inherit from [RenderObject] directly. This allows it to define its own layout protocol by using a new subclass of [Constraints] rather than using [BoxConstraints], and by potentially using an entirely new set of objects and values to represent the result of the output rather than just a [Size]. This increased flexibility comes at the cost of not being able to rely on the features of [RenderBox]. For example, [RenderBox] implements an intrinsic sizing protocol that allows you to measure a child without fully laying it out, in such a way that if that child changes size, the parent will be laid out again (to take into account the new dimensions of the child). This is a subtle and bug-prone feature to get right.

Most aspects of writing a [RenderBox] apply to writing a [RenderObject] as well, and therefore the discussion at [RenderBox] is recommended background reading. The main differences are around layout and hit testing, since those are the aspects that [RenderBox] primarily specializes.

### Layout

A layout protocol begins with a subclass of [Constraints]. See the discussion at [Constraints] for more information on how to write a [Constraints] subclass.

The [performLayout] method should take the [constraints], and apply them. The output of the layout algorithm is fields set on the object that describe the geometry of the object for the purposes of the parent's layout. For example, with [RenderBox] the output is the [RenderBox.size] field. This output should only be read by the parent if the parent specified `parentUsesSize` as true when calling [layout] on the child.

Anytime anything changes on a render object that would affect the layout of that object, it should call [markNeedsLayout].

### Hit Testing

Hit testing is even more open-ended than layout. There is no method to override, you are expected to provide one.

The general behavior of your hit-testing method should be similar to the behavior described for [RenderBox]. The main difference is that the input need not be an [Offset]. You are also allowed to use a different subclass of [HitTestEntry] when adding entries to the [HitTestResult]. When the [handleEvent] method is called, the same object that was added to the [HitTestResult] will be passed in, so it can be used to track information like the precise coordinate of the hit, in whatever coordinate system is used by the new layout protocol.

### Adapting from one protocol to another

In general, the root of a Flutter render object tree is a [RenderView]. This object has a single child, which must be a [RenderBox]. Thus, if you want to have a custom [RenderObject] subclass in the render tree, you have two choices: you either need to replace the [RenderView] itself, or you need to have a [RenderBox] that has your class as its child. (The latter is the much more common case.)

This [RenderBox] subclass converts from the box protocol to the protocol of your class.

In particular, this means that for hit testing it overrides [RenderBox.hitTest], and calls whatever method you have in your class for hit testing.

Similarly, it overrides [performLayout] to create a [Constraints] object appropriate for your class and passes that to the child's [layout] method.

### Layout interactions between render objects

In general, the layout of a render object should only depend on the output of its child's layout, and then only if `parentUsesSize` is set to true in the [layout] call. Furthermore, if it is set to true, the parent must call the child's [layout] if the child is to be rendered, because otherwise the parent will not be notified when the child changes its layout outputs.

It is possible to set up render object protocols that transfer additional information. For example, in the [RenderBox] protocol you can query your children's intrinsic dimensions and baseline geometry. However, if this is done then it is imperative that the child call [markNeedsLayout] on the parent any time that additional information changes, if the parent used it in the last layout phase. For an example of how to implement this, see the [RenderBox.markNeedsLayout] method. It overrides [RenderObject.markNeedsLayout] so that if a parent has queried the intrinsic or baseline information, it gets marked dirty whenever the child's geometry changes.

## 构造函数

### new

```dart
RenderObject()
```

Initializes internal fields for subclasses.

## 静态属性

### debugActiveLayout
no setter
The render object that is actively computing layout.

Only valid when asserts are enabled. In release builds, always returns null.

### debugActivePaint
no setter
The render object that is actively painting.

Only valid when asserts are enabled. In release builds, always returns null.

### debugCheckingIntrinsics
When true, a debug method ([debugAssertDoesMeetConstraints], for instance) is currently executing asserts for verifying the consistent behavior of intrinsic dimensions methods.

This is typically set by framework debug methods. It is read by tests to selectively ignore custom layout callbacks. It should not be set outside of intrinsic-checking debug methods, and should not be checked in release mode (where it will always be false).

## 实例属性

### alwaysNeedsCompositing
no setter
Whether this render object always needs compositing.

Override this in subclasses to indicate that your paint function always creates at least one composited layer. For example, videos should return true if they use hardware decoders.

You must call [markNeedsCompositingBitsUpdate] if the value of this getter changes. (This is implied when [adoptChild] or [dropChild] are called.)

### attached
no setter
Whether the render tree this render object belongs to is attached to a [PipelineOwner].

This becomes true during the call to [attach], and becomes false during the call to [detach].

### constraints
no setter
The layout constraints most recently supplied by the parent.

If layout has not yet happened, accessing this getter will throw a [StateError] exception.

### debugCanParentUseSize
no setter
Whether the parent render object is permitted to use this render object's size.

Determined by the `parentUsesSize` parameter to [layout].

Only valid when asserts are enabled. In release builds, throws.

### debugCreator
The object responsible for creating this render object.

Used in debug messages.

See also:

- [DebugCreator], which the [widgets] library uses as values for this field.

### debugDisposed
no setter
Whether this has been disposed.

If asserts are disabled, this property is always null.

### debugDoingThisLayout
no setter
Whether [performLayout] for this render object is currently running.

Only valid when asserts are enabled. In release builds, always returns false.

### debugDoingThisLayoutWithCallback
no setter
Whether [invokeLayoutCallback] for this render object is currently running.

Layout callbacks are a special part of this render object's layout phase: they are allowed to mutate child lists and dirty render subtrees while the callback is executing. This flag lets debug-only assertions distinguish that special callback phase from the regular [performLayout] body.

This does not imply that a widget rebuild is currently in progress. A layout callback can trigger rebuild work by mutating the render or element tree, but this flag only describes the synchronous callback passed to [invokeLayoutCallback].

### debugDoingThisPaint
no setter
Whether [paint] for this render object is currently running.

Only valid when asserts are enabled. In release builds, always returns false.

### debugDoingThisResize
no setter
Whether [performResize] for this render object is currently running.

Only valid when asserts are enabled. In release builds, always returns false.

### debugLayer
no setter
In debug mode, the compositing layer that this render object uses to repaint.

This getter is intended for debugging purposes only. In release builds, it always returns null. In debug builds, it returns the layer even if the layer is dirty.

For production code, consider [layer].

### debugLayoutParent
no setter
The [RenderObject] that's expected to call [layout] on this [RenderObject] in its [performLayout] implementation.

This method is used to implement an assert that ensures the render subtree actively performing layout can not get accidentally mutated. It's only implemented in debug mode and always returns null in release mode.

The default implementation returns [parent] and overriding is rarely needed. A [RenderObject] subclass that expects its [RenderObject.performLayout] to be called from a different [RenderObject] that's not its [parent] should override this property to return the actual layout parent.

### debugNeedsCompositedLayerUpdate
no setter
Whether this render object's layer information is dirty.

This is only set in debug mode. In general, render objects should not need to condition their runtime behavior on whether they are dirty or not, since they should only be marked dirty immediately prior to being laid out and painted. Always returns false in non-debug builds.

It is intended to be used by tests and asserts.

### debugNeedsLayout
no setter
Whether this render object's layout information is dirty.

This is only set in debug mode. In general, render objects should not need to condition their runtime behavior on whether they are dirty or not, since they should only be marked dirty immediately prior to being laid out and painted. Always returns false in non-debug builds.

It is intended to be used by tests and asserts.

### debugNeedsPaint
no setter
Whether this render object's paint information is dirty.

This is only set in debug mode. In general, render objects should not need to condition their runtime behavior on whether they are dirty or not, since they should only be marked dirty immediately prior to being laid out and painted. Always returns false in non-debug builds.

It is intended to be used by tests and asserts.

It is possible (and indeed, quite common) for [debugNeedsPaint] to be false and [debugNeedsLayout] to be true. The render object will still be repainted in the next frame when this is the case, because the [markNeedsPaint] method is implicitly called by the framework after a render object is laid out, prior to the paint phase.

### debugNeedsSemanticsUpdate
no setter
Whether the semantics of this render object is dirty and await the update.

Always returns false in release mode.

### debugSemantics
no setter
The semantics of this render object.

Exposed only for testing and debugging. To learn about the semantics of render objects in production, obtain a [SemanticsHandle] from [PipelineOwner.ensureSemantics].

Only valid in debug and profile mode. In release builds, always returns null.

### depth
no setter
The depth of this render object in the render tree.

The depth of nodes in a tree monotonically increases as you traverse down the tree: a node always has a [depth] greater than its ancestors. There's no guarantee regarding depth between siblings.

The [depth] of a child can be more than one greater than the [depth] of the parent, because the [depth] values are never decreased: all that matters is that it's greater than the parent. Consider a tree with a root node A, a child B, and a grandchild C. Initially, A will have [depth] 0, B [depth] 1, and C [depth] 2. If C is moved to be a child of A, sibling of B, then the numbers won't change. C's [depth] will still be 2.

The depth of a node is used to ensure that nodes are processed in depth order.  The [depth] is automatically maintained by the [adoptChild] and [dropChild] methods.

### isRepaintBoundary
no setter
Whether this render object repaints separately from its parent.

Override this in subclasses to indicate that instances of your class ought to repaint independently. For example, render objects that repaint frequently might want to repaint themselves without requiring their parent to repaint.

If this getter returns true, the [paintBounds] are applied to this object and all descendants. The framework invokes [RenderObject.updateCompositedLayer] to create an [OffsetLayer] and assigns it to the [layer] field. Render objects that declare themselves as repaint boundaries must not replace the layer created by the framework.

If the value of this getter changes, [markNeedsCompositingBitsUpdate] must be called.

See [RepaintBoundary] for more information about how repaint boundaries function.

### layer
no setter
The compositing layer that this render object uses to repaint.

If this render object is not a repaint boundary, it is the responsibility of the [paint] method to populate this field. If [needsCompositing] is true, this field may be populated with the root-most layer used by the render object implementation. When repainting, instead of creating a new layer the render object may update the layer stored in this field for better performance. It is also OK to leave this field as null and create a new layer on every repaint, but without the performance benefit. If [needsCompositing] is false, this field must be set to null either by never populating this field, or by setting it to null when the value of [needsCompositing] changes from true to false.

If a new layer is created and stored in some other field on the render object, the render object must use a [LayerHandle] to store it. A layer handle will prevent the layer from being disposed before the render object is finished with it, and it will also make sure that the layer gets appropriately disposed when the render object creates a replacement or nulls it out. The render object must null out the [LayerHandle.layer] in its [dispose] method.

If this render object is a repaint boundary, the framework automatically creates an [OffsetLayer] and populates this field prior to calling the [paint] method. The [paint] method must not replace the value of this field.

### needsCompositing
no setter
Whether we or one of our descendants has a compositing layer.

If this node needs compositing as indicated by this bit, then all ancestor nodes will also need compositing.

Only legal to call after [PipelineOwner.flushLayout] and [PipelineOwner.flushCompositingBits] have been called.

### owner
no setter
The owner for this render object (null if unattached).

The entire render tree that this render object belongs to will have the same owner.

### paintBounds
no setter
An estimate of the bounds within which this render object will paint. Useful for debugging flags such as [debugPaintLayerBordersEnabled].

These are also the bounds used by [showOnScreen] to make a [RenderObject] visible on screen.

### parent
no setter
The parent of this render object in the render tree.

The [parent] of the root node in the render tree is null.

### parentData
Data for use by the parent render object.

The parent data is used by the render object that lays out this object (typically this object's parent in the render tree) to store information relevant to itself and to any other nodes who happen to know exactly what the data means. The parent data is opaque to the child.

- The parent data field must not be directly set, except by calling [setupParentData] on the parent node.
- The parent data can be set before the child is added to the parent, by calling [setupParentData] on the future parent node.
- The conventions for using the parent data depend on the layout protocol used between the parent and child. For example, in box layout, the parent data is completely opaque but in sector layout the child is permitted to read some fields of the parent data.

### semanticBounds
no setter
The bounding box, in the local coordinate system, of this object, for accessibility purposes.

### sizedByParent
no setter
Whether the constraints are the only input to the sizing algorithm (in particular, child nodes have no impact).

Returning false is always correct, but returning true can be more efficient when computing the size of this render object because we don't need to recompute the size if the constraints don't change.

Typically, subclasses will always return the same value. If the value can change, then, when it does change, the subclass should make sure to call [markNeedsLayoutForSizedByParentChange].

Subclasses that return true must not change the dimensions of this render object in [performLayout]. Instead, that work should be done by [performResize] or - for subclasses of [RenderBox] - in [RenderBox.computeDryLayout].

## 实例方法

### adoptChild

```dart
void adoptChild(RenderObject child)
```

Called by subclasses when they decide a render object is a child.

Only for use by subclasses when changing their child lists. Calling this in other cases will lead to an inconsistent tree and probably cause crashes.

### applyPaintTransform

```dart
void applyPaintTransform(
  covariant RenderObject child,
  Matrix4 transform,
)
```

Applies the transform that would be applied when painting the given child to the given matrix.

Used by coordinate conversion functions ([getTransformTo], for example) to translate coordinates local to one render object into coordinates local to another render object.

Some RenderObjects will provide a zeroed out matrix in this method, indicating that the child should not paint anything or respond to hit tests currently. A parent may supply a non-zero matrix even though it does not paint its child currently, for example if the parent is a [RenderOffstage] with `offstage` set to true. In both of these cases, the parent must return `false` from [paintsChild].

### assembleSemanticsNode

```dart
void assembleSemanticsNode(
  SemanticsNode node,
  SemanticsConfiguration config,
  Iterable<SemanticsNode> children,
)
```

Assemble the [SemanticsNode] for this [RenderObject].

If [describeSemanticsConfiguration] sets [SemanticsConfiguration.isSemanticBoundary] to true, this method is called with the `node` created for this [RenderObject], the `config` to be applied to that node and the `children` [SemanticsNode]s that descendants of this RenderObject have generated.

By default, the method will annotate `node` with `config` and add the `children` to it.

Subclasses can override this method to add additional [SemanticsNode]s to the tree. If new [SemanticsNode]s are instantiated in this method they must be disposed in [clearSemantics].

### attach

```dart
void attach(PipelineOwner owner)
```

Mark this render object as attached to the given owner.

Typically called only from the [parent]'s [attach] method, and by the [owner] to mark the root of a tree as attached.

Subclasses with children should override this method to [attach] all their children to the same [owner] after calling the inherited method, as in `super.attach(owner)`.

### clearSemantics

```dart
void clearSemantics()
```

Removes all semantics from this render object and its descendants.

Should only be called on objects whose [parent] is not a [RenderObject].

Override this method if you instantiate new [SemanticsNode]s in an overridden [assembleSemanticsNode] method, to dispose of those nodes.

### debugAssertDoesMeetConstraints

```dart
void debugAssertDoesMeetConstraints()
```

Verify that the object's constraints are being met. Override this function in a subclass to verify that your state matches the constraints object. This function is only called when asserts are enabled (i.e. in debug mode) and only when needsLayout is false. If the constraints are not met, it should assert or throw an exception.

### debugPaint

```dart
void debugPaint(PaintingContext context, Offset offset)
```

Override this method to paint debugging information.

### debugRegisterRepaintBoundaryPaint

```dart
void debugRegisterRepaintBoundaryPaint({
  bool includedParent = true,
  bool includedChild = false,
})
```

Called, in debug mode, if [isRepaintBoundary] is true, when either the this render object or its parent attempt to paint.

This can be used to record metrics about whether the node should actually be a repaint boundary.

### debugResetSize

```dart
void debugResetSize()
```

If a subclass has a "size" (the state controlled by `parentUsesSize`, whatever it is in the subclass, e.g. the actual `size` property of [RenderBox]), and the subclass verifies that in debug mode this "size" property isn't used when [debugCanParentUseSize] isn't set, then that subclass should override [debugResetSize] to reapply the current values of [debugCanParentUseSize] to that state.

### describeApproximatePaintClip

```dart
Rect? describeApproximatePaintClip(covariant RenderObject child)
```

Returns a rect in this object's coordinate system that describes the approximate bounding box of the clip rect that would be applied to the given child during the paint phase, if any.

Returns null if the child would not be clipped.

This is used in the semantics phase to avoid including children that are not physically visible.

RenderObjects that respect a [Clip] behavior when painting _must_ respect that same behavior when describing this value. For example, if passing [Clip.none] to [PaintingContext.pushClipRect] as the `clipBehavior`, then the implementation of this method must return null.

### describeForError

```dart
DiagnosticsNode describeForError(
  String name, {
  DiagnosticsTreeStyle style = DiagnosticsTreeStyle.shallow,
})
```

Adds a debug representation of a [RenderObject] optimized for including in error messages.

The default [style] of [DiagnosticsTreeStyle.shallow] ensures that all of the properties of the render object are included in the error output but none of the children of the object are.

You should always include a RenderObject in an error message if it is the [RenderObject] causing the failure or contract violation of the error.

### describeSemanticsClip

```dart
Rect? describeSemanticsClip(covariant RenderObject? child)
```

Returns a rect in this object's coordinate system that describes which [SemanticsNode]s produced by the `child` should be included in the semantics tree. [SemanticsNode]s from the `child` that are positioned outside of this rect will be dropped. Child [SemanticsNode]s that are positioned inside this rect, but outside of [describeApproximatePaintClip] will be included in the tree marked as hidden. Child [SemanticsNode]s that are inside of both rect will be included in the tree as regular nodes.

This method only returns a non-null value if the semantics clip rect is different from the rect returned by [describeApproximatePaintClip]. If the semantics clip rect and the paint clip rect are the same, this method returns null.

A viewport would typically implement this method to include semantic nodes in the semantics tree that are currently hidden just before the leading or just after the trailing edge. These nodes have to be included in the semantics tree to implement implicit accessibility scrolling on iOS where the viewport scrolls implicitly when moving the accessibility focus from the last visible node in the viewport to the first hidden one.

See also:

- [RenderViewportBase.cacheExtent], used by viewports to extend their semantics clip beyond their approximate paint clip.

### describeSemanticsConfiguration

```dart
void describeSemanticsConfiguration(SemanticsConfiguration config)
```

Report the semantics of this node, for example for accessibility purposes.

This method should be overridden by subclasses that have interesting semantic information.

The given [SemanticsConfiguration] object is mutable and should be annotated in a manner that describes the current state. No reference should be kept to that object; mutating it outside of the context of the [describeSemanticsConfiguration] call (for example as a result of asynchronous computation) will at best have no useful effect and at worse will cause crashes as the data will be in an inconsistent state.

{@tool snippet}

The following snippet will describe the node as a button that responds to tap actions.

```dart
abstract class SemanticButtonRenderObject extends RenderObject {
  @override
  void describeSemanticsConfiguration(SemanticsConfiguration config) {
    super.describeSemanticsConfiguration(config);
    config
      ..onTap = _handleTap
      ..label = 'I am a button'
      ..isButton = true;
  }

  void _handleTap() {
    // Do something.
  }
}
```
{@end-tool}

### detach

```dart
void detach()
```

Mark this render object as detached from its [PipelineOwner].

Typically called only from the [parent]'s [detach], and by the [owner] to mark the root of a tree as detached.

Subclasses with children should override this method to [detach] all their children after calling the inherited method, as in `super.detach()`.

### dispose

```dart
void dispose()
```

Release any resources held by this render object.

The object that creates a RenderObject is in charge of disposing it. If this render object has created any children directly, it must dispose of those children in this method as well. It must not dispose of any children that were created by some other object, such as a [RenderObjectElement]. Those children will be disposed when that element unmounts, which may be delayed if the element is moved to another part of the tree.

Implementations of this method must end with a call to the inherited method, as in `super.dispose()`.

The object is no longer usable after calling dispose.

### dropChild

```dart
void dropChild(RenderObject child)
```

Called by subclasses when they decide a render object is no longer a child.

Only for use by subclasses when changing their child lists. Calling this in other cases will lead to an inconsistent tree and probably cause crashes.

### getTransformTo

```dart
Matrix4 getTransformTo(RenderObject? target)
```

{@template flutter.rendering.RenderObject.getTransformTo}
Applies the paint transform from this [RenderObject] to the `target` [RenderObject].

Returns a matrix that maps the local paint coordinate system to the coordinate system of `target`, or a [Matrix4.zero] if the paint transform can not be computed.

This method throws an exception when the `target` is not in the same render tree as this [RenderObject], as the behavior is undefined.

This method ignores [RenderObject.paintsChild]. This means it will still try to compute the paint transform even if this [RenderObject] or `target` is currently not visible.

If `target` is null, this method returns a matrix that maps from the local paint coordinate system to the coordinate system of the [PipelineOwner.rootNode].
{@endtemplate}

For the render tree owned by the [RendererBinding] (i.e. for the main render tree displayed on the device) this means that this method maps to the global coordinate system in logical pixels. To get physical pixels, use [applyPaintTransform] from the [RenderView] to further transform the coordinate.

### handleEvent

```dart
void handleEvent(PointerEvent event, covariant HitTestEntry entry)
```

override
Override this method to handle pointer events that hit this render object.

### invokeLayoutCallback

```dart
void invokeLayoutCallback(LayoutCallback<T> callback)
```

Allows mutations to be made to this object's child list (and any descendants) as well as to any other dirty nodes in the render tree owned by the same [PipelineOwner] as this object. The `callback` argument is invoked synchronously, and the mutations are allowed only during that callback's execution.

This exists to allow child lists to be built on-demand during layout (e.g. based on the object's size), and to enable nodes to be moved around the tree as this happens (e.g. to handle [GlobalKey] reparenting), while still ensuring that any particular node is only laid out once per frame.

Calling this function disables a number of assertions that are intended to catch likely bugs. As such, using this function is generally discouraged.

This function can only be called during layout.

### layout

```dart
void layout(Constraints constraints, {bool parentUsesSize = false})
```

Compute the layout for this render object.

This method is the main entry point for parents to ask their children to update their layout information. The parent passes a constraints object, which informs the child as to which layouts are permissible. The child is required to obey the given constraints.

If the parent reads information computed during the child's layout, the parent must pass true for `parentUsesSize`. In that case, the parent will be marked as needing layout whenever the child is marked as needing layout because the parent's layout information depends on the child's layout information. If the parent uses the default value (false) for `parentUsesSize`, the child can change its layout information (subject to the given constraints) without informing the parent.

Subclasses should not override [layout] directly. Instead, they should override [performResize] and/or [performLayout]. The [layout] method delegates the actual work to [performResize] and [performLayout].

The parent's [performLayout] method should call the [layout] of all its children unconditionally. It is the [layout] method's responsibility (as implemented here) to return early if the child does not need to do any work to update its layout information.

### markNeedsCompositedLayerUpdate

```dart
void markNeedsCompositedLayerUpdate()
```

Mark this render object as having changed a property on its composited layer.

Render objects that have a composited layer have [isRepaintBoundary] equal to true may update the properties of that composited layer without repainting their children. If this render object is a repaint boundary but does not yet have a composited layer created for it, this method will instead mark the nearest repaint boundary parent as needing to be painted.

If this method is called on a render object that is not a repaint boundary or is a repaint boundary but hasn't been composited yet, it is equivalent to calling [markNeedsPaint].

See also:

- [RenderOpacity], which uses this method when its opacity is updated to update the layer opacity without repainting children.

### markNeedsCompositingBitsUpdate

```dart
void markNeedsCompositingBitsUpdate()
```

Mark the compositing state for this render object as dirty.

This is called to indicate that the value for [needsCompositing] needs to be recomputed during the next [PipelineOwner.flushCompositingBits] engine phase.

When the subtree is mutated, we need to recompute our [needsCompositing] bit, and some of our ancestors need to do the same (in case ours changed in a way that will change theirs). To this end, [adoptChild] and [dropChild] call this method, and, as necessary, this method calls the parent's, etc, walking up the tree to mark all the nodes that need updating.

This method does not schedule a rendering frame, because since it cannot be the case that _only_ the compositing bits changed, something else will have scheduled a frame for us.

### markNeedsLayout

```dart
void markNeedsLayout()
```

Mark this render object's layout information as dirty, and either register this object with its [PipelineOwner], or defer to the parent, depending on whether this object is a relayout boundary or not respectively.

## Background

Rather than eagerly updating layout information in response to writes into a render object, we instead mark the layout information as dirty, which schedules a visual update. As part of the visual update, the rendering pipeline updates the render object's layout information.

This mechanism batches the layout work so that multiple sequential writes are coalesced, removing redundant computation.

If a render object's parent indicates that it uses the size of one of its render object children when computing its layout information, this function, when called for the child, will also mark the parent as needing layout. In that case, since both the parent and the child need to have their layout recomputed, the pipeline owner is only notified about the parent; when the parent is laid out, it will call the child's [layout] method and thus the child will be laid out as well.

Once [markNeedsLayout] has been called on a render object, [debugNeedsLayout] returns true for that render object until just after the pipeline owner has called [layout] on the render object.

## Special cases

Some subclasses of [RenderObject], notably [RenderBox], have other situations in which the parent needs to be notified if the child is dirtied (e.g., if the child's intrinsic dimensions or baseline changes). Such subclasses override markNeedsLayout and either call `super.markNeedsLayout()`, in the normal case, or call [markParentNeedsLayout], in the case where the parent needs to be laid out as well as the child.

If [sizedByParent] has changed, calls [markNeedsLayoutForSizedByParentChange] instead of [markNeedsLayout].

### markNeedsLayoutForSizedByParentChange

```dart
void markNeedsLayoutForSizedByParentChange()
```

Mark this render object's layout information as dirty (like [markNeedsLayout]), and additionally also handle any necessary work to handle the case where [sizedByParent] has changed value.

This should be called whenever [sizedByParent] might have changed.

Only call this if [parent] is not null.

### markNeedsPaint

```dart
void markNeedsPaint()
```

Mark this render object as having changed its visual appearance.

Rather than eagerly updating this render object's display list in response to writes, we instead mark the render object as needing to paint, which schedules a visual update. As part of the visual update, the rendering pipeline will give this render object an opportunity to update its display list.

This mechanism batches the painting work so that multiple sequential writes are coalesced, removing redundant computation.

Once [markNeedsPaint] has been called on a render object, [debugNeedsPaint] returns true for that render object until just after the pipeline owner has called [paint] on the render object.

See also:

- [RepaintBoundary], to scope a subtree of render objects to their own layer, thus limiting the number of nodes that [markNeedsPaint] must mark dirty.

### markNeedsSemanticsUpdate

```dart
void markNeedsSemanticsUpdate()
```

Mark this node as needing an update to its semantics description.

This must be called whenever the semantics configuration of this [RenderObject] as annotated by [describeSemanticsConfiguration] changes in any way to update the semantics tree.

### markParentNeedsLayout

```dart
void markParentNeedsLayout()
```

Mark this render object's layout information as dirty, and then defer to the parent.

This function should only be called from [markNeedsLayout] or [markNeedsLayoutForSizedByParentChange] implementations of subclasses that introduce more reasons for deferring the handling of dirty layout to the parent. See [markNeedsLayout] for details.

Only call this if [parent] is not null.

### paint

```dart
void paint(PaintingContext context, Offset offset)
```

Paint this render object into the given context at the given offset.

Subclasses should override this method to provide a visual appearance for themselves. The render object's local coordinate system is axis-aligned with the coordinate system of the context's canvas and the render object's local origin (i.e, x=0 and y=0) is placed at the given offset in the context's canvas.

Do not call this function directly. If you wish to paint yourself, call [markNeedsPaint] instead to schedule a call to this function. If you wish to paint one of your children, call [PaintingContext.paintChild] on the given `context`.

When painting one of your children (via a paint child function on the given context), the current canvas held by the context might change because draw operations before and after painting children might need to be recorded on separate compositing layers.

### paintsChild

```dart
bool paintsChild(covariant RenderObject child)
```

Whether the given child would be painted if [paint] were called.

Some RenderObjects skip painting their children if they are configured to not produce any visible effects. For example, a [RenderOffstage] with its `offstage` property set to true, or a [RenderOpacity] with its opacity value set to zero.

In these cases, the parent may still supply a non-zero matrix in [applyPaintTransform] to inform callers about where it would paint the child if the child were painted at all. Alternatively, the parent may supply a zeroed out matrix if it would not otherwise be able to determine a valid matrix for the child and thus cannot meaningfully determine where the child would paint.

### performLayout

```dart
void performLayout()
```

Do the work of computing the layout for this render object.

Do not call this function directly: call [layout] instead. This function is called by [layout] when there is actually work to be done by this render object during layout. The layout constraints provided by your parent are available via the [constraints] getter.

If [sizedByParent] is true, then this function should not actually change the dimensions of this render object. Instead, that work should be done by [performResize]. If [sizedByParent] is false, then this function should both change the dimensions of this render object and instruct its children to layout.

In implementing this function, you must call [layout] on each of your children, passing true for parentUsesSize if your layout information is dependent on your child's layout information. Passing true for parentUsesSize ensures that this render object will undergo layout if the child undergoes layout. Otherwise, the child can change its layout information without informing this render object.

Some special [RenderObject] subclasses (such as the one used by [OverlayPortal.overlayChildLayoutBuilder]) call [applyPaintTransform] in their [performLayout] implementation. To ensure such [RenderObject]s get the up-to-date paint transform, [RenderObject] subclasses should typically update the paint transform (as reported by [applyPaintTransform]) in this method instead of [paint].

### performResize

```dart
void performResize()
```

{@template flutter.rendering.RenderObject.performResize}
Updates the render objects size using only the constraints.

Do not call this function directly: call [layout] instead. This function is called by [layout] when there is actually work to be done by this render object during layout. The layout constraints provided by your parent are available via the [constraints] getter.

This function is called only if [sizedByParent] is true.
{@endtemplate}

Subclasses that set [sizedByParent] to true should override this method to compute their size. Subclasses of [RenderBox] should consider overriding [RenderBox.computeDryLayout] instead.

### reassemble

```dart
void reassemble()
```

Cause the entire subtree rooted at the given [RenderObject] to be marked dirty for layout, paint, etc, so that the effects of a hot reload can be seen, or so that the effect of changing a global debug flag (such as [debugPaintSizeEnabled]) can be applied.

This is called by the [RendererBinding] in response to the `ext.flutter.reassemble` hook, which is used by development tools when the application code has changed, to cause the widget tree to pick up any changed implementations.

This is expensive and should not be called except during development.

See also:

- [BindingBase.reassembleApplication]

### redepthChild

```dart
void redepthChild(RenderObject child)
```

Adjust the [depth] of the given [child] to be greater than this node's own [depth].

Only call this method from overrides of [redepthChildren].

### redepthChildren

```dart
void redepthChildren()
```

Adjust the [depth] of this node's children, if any.

Override this method in subclasses with child nodes to call [redepthChild] for each child. Do not call this method directly.

### replaceRootLayer

```dart
void replaceRootLayer(OffsetLayer rootLayer)
```

Replace the layer. This is only valid for the root of a render object subtree (whatever object [scheduleInitialPaint] was called on).

This might be called if, e.g., the device pixel ratio changed.

### scheduleInitialLayout

```dart
void scheduleInitialLayout()
```

Bootstrap the rendering pipeline by scheduling the very first layout.

Requires this render object to be attached and that this render object is the root of the render tree.

See [RenderView] for an example of how this function is used.

### scheduleInitialPaint

```dart
void scheduleInitialPaint(ContainerLayer rootLayer)
```

Bootstrap the rendering pipeline by scheduling the very first paint.

Requires that this render object is attached, is the root of the render tree, and has a composited layer.

See [RenderView] for an example of how this function is used.

### scheduleInitialSemantics

```dart
void scheduleInitialSemantics()
```

Bootstrap the semantics reporting mechanism by marking this node as needing a semantics update.

Requires that this render object is attached, and is the root of the render tree.

See [RendererBinding] for an example of how this function is used.

### sendSemanticsEvent

```dart
void sendSemanticsEvent(SemanticsEvent semanticsEvent)
```

Sends a [SemanticsEvent] associated with this render object's [SemanticsNode].

If this render object has no semantics information, the first parent render object with a non-null semantic node is used.

If semantics are disabled, no events are dispatched.

See [SemanticsNode.sendEvent] for a full description of the behavior.

### setupParentData

```dart
void setupParentData(covariant RenderObject child)
```

Override to setup parent data correctly for your children.

You can call this function to set up the parent data for child before the child is added to the parent's child list.

### showOnScreen

```dart
void showOnScreen({
  RenderObject? descendant,
  Rect? rect,
  Duration duration = Duration.zero,
  Curve curve = Curves.ease,
})
```

Attempt to make (a portion of) this or a descendant [RenderObject] visible on screen.

If `descendant` is provided, that [RenderObject] is made visible. If `descendant` is omitted, this [RenderObject] is made visible.

The optional `rect` parameter describes which area of that [RenderObject] should be shown on screen. If `rect` is null, the entire [RenderObject] (as defined by its [paintBounds]) will be revealed. The `rect` parameter is interpreted relative to the coordinate system of `descendant` if that argument is provided and relative to this [RenderObject] otherwise.

The `duration` parameter can be set to a non-zero value to bring the target object on screen in an animation defined by `curve`.

See also:

- [RenderViewportBase.showInViewport], which [RenderViewportBase] and [SingleChildScrollView] delegate this method to.

### toStringDeep

```dart
String toStringDeep({
  String prefixLineOne = '',
  String? prefixOtherLines = '',
  DiagnosticLevel minLevel = DiagnosticLevel.debug,
  int wrapWidth = 65,
})
```

override
Returns a description of the tree rooted at this node. If the prefix argument is provided, then every line in the output will be prefixed by that string.

### toStringShallow

```dart
String toStringShallow({
  String joiner = ', ',
  DiagnosticLevel minLevel = DiagnosticLevel.debug,
})
```

override
Returns a one-line detailed description of the render object. This description is often somewhat long.

This includes the same information for this RenderObject as given by [toStringDeep], but does not recurse to any children.

### toStringShort

```dart
String toStringShort()
```

override
Returns a human understandable name.

### updateCompositedLayer

```dart
OffsetLayer updateCompositedLayer({
  required covariant OffsetLayer? oldLayer,
})
```

Update the composited layer owned by this render object.

This method is called by the framework when [isRepaintBoundary] is true.

If [oldLayer] is `null`, this method must return a new [OffsetLayer] (or subtype thereof). If [oldLayer] is not `null`, then this method must reuse the layer instance that is provided - it is an error to create a new layer in this instance. The layer will be disposed by the framework when either the render object is disposed or if it is no longer a repaint boundary.

The [OffsetLayer.offset] property will be managed by the framework and must not be updated by this method.

If a property of the composited layer needs to be updated, the render object must call [markNeedsCompositedLayerUpdate] which will schedule this method to be called without repainting children. If this widget was marked as needing to paint and needing a composited layer update, this method is only called once.

### visitChildren

```dart
void visitChildren(RenderObjectVisitor visitor)
```

Calls visitor for each immediate child of this render object.

Override in subclasses with children and call the visitor for each child.

### visitChildrenForSemantics

```dart
void visitChildrenForSemantics(RenderObjectVisitor visitor)
```

Called when collecting the semantics of this node.

The implementation has to return the children in paint order skipping all children that are not semantically relevant (e.g. because they are invisible).

The default implementation mirrors the behavior of [visitChildren] (which is supposed to walk all the children).

