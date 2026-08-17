---
title: PipelineManifold
slug: PipelineManifold-class
---

管理 [PipelineOwner] 树。

同一棵树内的所有 [PipelineOwner] 都附加到同一个 [PipelineManifold] 上，这使它们能够访问共享功能，例如请求视觉更新（通过调用 [requestVisualUpdate]）。这样一来，[PipelineManifold] 让 [PipelineOwner] 能够访问通常由绑定提供的功能，而无需将 [PipelineOwner] 与特定的绑定实现绑定在一起。

[PipelineOwner] 树的根节点通过将 manifold 传递给 [PipelineOwner.attach] 来附加到 [PipelineManifold] 上。子节点通过 [PipelineOwner.adoptChild] 被接纳时，会附加到与其父节点相同的 [PipelineManifold] 上。

[PipelineOwner] 可以向 [PipelineManifold] 注册监听器，以便在 [PipelineManifold] 提供的某些值发生变化时收到通知。

## 实例属性

### semanticsEnabled

no setter
连接到此 [PipelineManifold] 的 [PipelineOwner] 是否应收集语义信息并生成语义树。

当此属性值发生变化时，[PipelineManifold] 会通知其监听器（通过 [addListener] 和 [removeListener] 管理）。

另请参阅：

- [SemanticsBinding.semanticsEnabled]，[PipelineManifold] 的实现通常用它来支撑此属性。

## 实例方法

### requestVisualUpdate

```dart
void requestVisualUpdate()
```

当与此 [PipelineManifold] 相连的某个 [PipelineOwner] 所关联的 [RenderObject] 希望更新其视觉外观时，由该 [PipelineOwner] 调用此方法。

此函数的典型实现会调度一个任务，用于刷新流水线的各个阶段。此函数可能会在短时间内被多次调用，实现时应注意快速丢弃重复调用。

如果与此 [PipelineManifold] 相连的某个 [PipelineOwner] 配置了非空的 [PipelineOwner.onNeedVisualUpdate] 回调，则该 [PipelineOwner] 会调用该回调，而不是调用此方法。

另请参阅：

- [SchedulerBinding.ensureVisualUpdate]，[PipelineManifold] 的实现通常调用它来实现此方法。
