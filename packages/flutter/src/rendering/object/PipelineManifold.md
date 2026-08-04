---
title: PipelineManifold
slug: PipelineManifold-class
---

Manages a tree of [PipelineOwner]s.

All [PipelineOwner]s within a tree are attached to the same [PipelineManifold], which gives them access to shared functionality such as requesting a visual update (by calling [requestVisualUpdate]). As such, the [PipelineManifold] gives the [PipelineOwner]s access to functionality usually provided by the bindings without tying the [PipelineOwner]s to a particular binding implementation.

The root of the [PipelineOwner] tree is attached to a [PipelineManifold] by passing the manifold to [PipelineOwner.attach]. Children are attached to the same [PipelineManifold] as their parent when they are adopted via [PipelineOwner.adoptChild].

[PipelineOwner]s can register listeners with the [PipelineManifold] to be informed when certain values provided by the [PipelineManifold] change.

## 实例属性

### semanticsEnabled
no setter
Whether [PipelineOwner]s connected to this [PipelineManifold] should collect semantics information and produce a semantics tree.

The [PipelineManifold] notifies its listeners (managed with [addListener] and [removeListener]) when this property changes its value.

See also:

- [SemanticsBinding.semanticsEnabled], which [PipelineManifold] implementations typically use to back this property.

## 实例方法

### requestVisualUpdate

```dart
void requestVisualUpdate()
```

Called by a [PipelineOwner] connected to this [PipelineManifold] when a [RenderObject] associated with that pipeline owner wishes to update its visual appearance.

Typical implementations of this function will schedule a task to flush the various stages of the pipeline. This function might be called multiple times in quick succession. Implementations should take care to discard duplicate calls quickly.

A [PipelineOwner] connected to this [PipelineManifold] will call [PipelineOwner.onNeedVisualUpdate] instead of this method if it has been configured with a non-null [PipelineOwner.onNeedVisualUpdate] callback.

See also:

- [SchedulerBinding.ensureVisualUpdate], which [PipelineManifold] implementations typically call to implement this method.

