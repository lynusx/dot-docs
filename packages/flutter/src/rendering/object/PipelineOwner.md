---
title: PipelineOwner
slug: PipelineOwner-class
---

The pipeline owner manages the rendering pipeline.

The pipeline owner provides an interface for driving the rendering pipeline and stores the state about which render objects have requested to be visited in each stage of the pipeline. To flush the pipeline, call the following functions in order:

1. [flushLayout] updates any render objects that need to compute their layout. During this phase, the size and position of each render object is calculated. Render objects might dirty their painting or compositing state during this phase. 2. [flushCompositingBits] updates any render objects that have dirty compositing bits. During this phase, each render object learns whether any of its children require compositing. This information is used during the painting phase when selecting how to implement visual effects such as clipping. If a render object has a composited child, it needs to use a [Layer] to create the clip in order for the clip to apply to the composited child (which will be painted into its own [Layer]). 3. [flushPaint] visits any render objects that need to paint. During this phase, render objects get a chance to record painting commands into [PictureLayer]s and construct other composited [Layer]s. 4. Finally, if semantics are enabled, [flushSemantics] will compile the semantics for the render objects. This semantic information is used by assistive technology to improve the accessibility of the render tree.

The [RendererBinding] holds the pipeline owner for the render objects that are visible on screen. You can create other pipeline owners to manage off-screen objects, which can flush their pipelines independently of the on-screen render objects.

[PipelineOwner]s can be organized in a tree to manage multiple render trees, where each [PipelineOwner] is responsible for one of the render trees. To build or modify the tree, call [adoptChild] or [dropChild]. During each of the different flush phases described above, a [PipelineOwner] will first perform the phase on the nodes it manages in its own render tree before calling the same flush method on its children. No assumption must be made about the order in which child [PipelineOwner]s are flushed.

A [PipelineOwner] may also be [attach]ed to a [PipelineManifold], which gives it access to platform functionality usually exposed by the bindings without tying it to a specific binding implementation. All [PipelineOwner]s in a given tree must be attached to the same [PipelineManifold]. This happens automatically during [adoptChild].

## 构造函数

### new

```dart
PipelineOwner({
  VoidCallback? onNeedVisualUpdate,
  VoidCallback? onSemanticsOwnerCreated,
  SemanticsUpdateCallback? onSemanticsUpdate,
  VoidCallback? onSemanticsOwnerDisposed,
})
```

Creates a pipeline owner.

Typically created by the binding (e.g., [RendererBinding]), but can be created separately from the binding to drive off-screen render objects through the rendering pipeline.

## 实例属性

### debugDoingLayout
no setter
Whether this pipeline is currently in the layout phase.

Specifically, whether [flushLayout] is currently running.

Only valid when asserts are enabled; in release builds, this always returns false.

### debugDoingPaint
no setter
Whether this pipeline is currently in the paint phase.

Specifically, whether [flushPaint] is currently running.

Only valid when asserts are enabled. In release builds, this always returns false.

### debugOutstandingSemanticsHandles
no setter
Deprecated.

Use [SemanticsBinding.debugOutstandingSemanticsHandles] instead. This API is broken because an outstanding semantics handle on a given pipeline owner doesn't mean that semantics are actually produced.

### nodesNeedingLayout
no setter
The [RenderObject]s representing relayout boundaries which need to be laid out in the next [flushLayout] pass.

Relayout boundaries are added when they are marked for layout. Subclasses of [PipelineOwner] may use them to invalidate caches or otherwise make performance optimizations. Since nodes may be marked for layout at any time, they are best checked during [flushLayout].

Relayout boundaries owned by child [PipelineOwner]s are not included here.

Boundaries appear in an arbitrary order, and may appear multiple times.

### nodesNeedingPaint
no setter
The [RenderObject]s which need to be painted in the next [flushPaint] pass.

[RenderObject]s marked with [RenderObject.isRepaintBoundary] are added when they are marked needing paint. Subclasses of [PipelineOwner] may use them to invalidate caches or otherwise make performance optimizations. Since nodes may be marked for layout at any time, they are best checked during [flushPaint].

Marked children of child [PipelineOwner]s are not included here.

### onNeedVisualUpdate
Called when a render object associated with this pipeline owner wishes to update its visual appearance.

Typical implementations of this function will schedule a task to flush the various stages of the pipeline. This function might be called multiple times in quick succession. Implementations should take care to discard duplicate calls quickly.

When the [PipelineOwner] is attached to a [PipelineManifold] and [onNeedVisualUpdate] is provided, the [onNeedVisualUpdate] callback is invoked instead of calling [PipelineManifold.requestVisualUpdate].

### onSemanticsOwnerCreated
Called whenever this pipeline owner creates a semantics object.

Typical implementations will schedule the creation of the initial semantics tree.

### onSemanticsOwnerDisposed
Called whenever this pipeline owner disposes its semantics owner.

Typical implementations will tear down the semantics tree.

### onSemanticsUpdate
Called whenever this pipeline owner's semantics owner emits a [SemanticsUpdate].

Typical implementations will delegate the [SemanticsUpdate] to a [FlutterView] that can handle the [SemanticsUpdate].

### rootNode
no setter
The unique object managed by this pipeline that has no parent.

### semanticsOwner
no setter
The object that is managing semantics for this pipeline owner, if any.

An owner is created by [ensureSemantics] or when the [PipelineManifold] to which this owner is connected has [PipelineManifold.semanticsEnabled] set to true. The owner is valid for as long as [PipelineManifold.semanticsEnabled] remains true or while there are outstanding [SemanticsHandle]s from calls to [ensureSemantics]. The [semanticsOwner] field will revert to null once both conditions are no longer met.

When [semanticsOwner] is null, the [PipelineOwner] skips all steps relating to semantics.

## 实例方法

### adoptChild

```dart
void adoptChild(PipelineOwner child)
```

Adds `child` to this [PipelineOwner].

During the phases of frame production (see [RendererBinding.drawFrame]), the parent [PipelineOwner] will complete a phase for the nodes it owns directly before invoking the flush method corresponding to the current phase on its child [PipelineOwner]s. For example, during layout, the parent [PipelineOwner] will first lay out its own nodes before calling [flushLayout] on its children. During paint, it will first paint its own nodes before calling [flushPaint] on its children. This order also applies for all the other phases.

No assumptions must be made about the order in which child [PipelineOwner]s are flushed.

No new children may be added after the [PipelineOwner] has started calling [flushLayout] on any of its children until the end of the current frame.

To remove a child, call [dropChild].

### attach

```dart
void attach(PipelineManifold manifold)
```

Mark this [PipelineOwner] as attached to the given [PipelineManifold].

Typically, this is only called directly on the root [PipelineOwner]. Children are automatically attached to their parent's [PipelineManifold] when [adoptChild] is called.

### detach

```dart
void detach()
```

Mark this [PipelineOwner] as detached.

Typically, this is only called directly on the root [PipelineOwner]. Children are automatically detached from their parent's [PipelineManifold] when [dropChild] is called.

### dispose

```dart
void dispose()
```

Release any resources held by this pipeline owner.

Prior to calling this method the pipeline owner must be removed from the pipeline owner tree, i.e. it must have neither a parent nor any children (see [dropChild]). It also must be [detach]ed from any [PipelineManifold].

The object is no longer usable after calling dispose.

### dropChild

```dart
void dropChild(PipelineOwner child)
```

Removes a child [PipelineOwner] previously added via [adoptChild].

This node will cease to call the flush methods on the `child` during frame production.

No children may be removed after the [PipelineOwner] has started calling [flushLayout] on any of its children until the end of the current frame.

### ensureSemantics

```dart
SemanticsHandle ensureSemantics({VoidCallback? listener})
```

Deprecated.

Call [SemanticsBinding.ensureSemantics] instead and optionally add a listener to [PipelineOwner.semanticsOwner]. This API is broken as calling it does not guarantee that semantics are produced.

### flushCompositingBits

```dart
void flushCompositingBits()
```

Updates the [RenderObject.needsCompositing] bits.

Called as part of the rendering pipeline after [flushLayout] and before [flushPaint].

### flushLayout

```dart
void flushLayout()
```

Update the layout information for all dirty render objects.

This function is one of the core stages of the rendering pipeline. Layout information is cleaned prior to painting so that render objects will appear on screen in their up-to-date locations.

See [RendererBinding] for an example of how this function is used.

### flushPaint

```dart
void flushPaint()
```

Update the display lists for all render objects.

This function is one of the core stages of the rendering pipeline. Painting occurs after layout and before the scene is recomposited so that scene is composited with up-to-date display lists for every render object.

See [RendererBinding] for an example of how this function is used.

### flushSemantics

```dart
void flushSemantics()
```

Update the semantics for render objects marked as needing a semantics update.

Initially, only the root node, as scheduled by [RenderObject.scheduleInitialSemantics], needs a semantics update.

This function is one of the core stages of the rendering pipeline. The semantics are compiled after painting and only after [RenderObject.scheduleInitialSemantics] has been called.

See [RendererBinding] for an example of how this function is used.

### requestVisualUpdate

```dart
void requestVisualUpdate()
```

Calls [onNeedVisualUpdate] if [onNeedVisualUpdate] is not null.

Used to notify the pipeline owner that an associated render object wishes to update its visual appearance.

### visitChildren

```dart
void visitChildren(PipelineOwnerVisitor visitor)
```

Calls `visitor` for each immediate child of this [PipelineOwner].

See also:

- [adoptChild] to add a child.
- [dropChild] to remove a child.

