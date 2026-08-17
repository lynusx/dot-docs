---
title: PipelineOwner
slug: PipelineOwner-class
---

流水线拥有者管理渲染流水线。

流水线拥有者提供了驱动渲染流水线的接口，并存储哪些渲染对象请求在流水线各阶段被访问的状态。要刷新流水线，请按以下顺序调用如下函数：

1. [flushLayout] 更新需要计算布局的渲染对象。在此阶段，会计算每个渲染对象的尺寸和位置。渲染对象在此阶段可能会弄脏其绘制或合成状态。2. [flushCompositingBits] 更新合成位被弄脏的渲染对象。在此阶段，每个渲染对象会得知其子组件中是否有需要合成的。这一信息会在绘制阶段用于选择如何实现裁剪等视觉效果。如果某个渲染对象有一个经过合成的子组件，则它需要使用 [Layer] 来创建裁剪，以便该裁剪能应用到该合成子组件上（该子组件会被绘制到自己的 [Layer] 中）。3. [flushPaint] 访问需要绘制的渲染对象。在此阶段，渲染对象有机会将绘制命令记录到 [PictureLayer] 中，并构造其他经过合成的 [Layer]。4. 最后，如果语义功能已启用，[flushSemantics] 会为渲染对象编译语义信息。辅助技术会使用这些语义信息来提升渲染树的无障碍性。

[RendererBinding] 持有屏幕上可见渲染对象对应的流水线拥有者。你可以创建其他流水线拥有者来管理屏幕外的对象，它们可以独立于屏幕上的渲染对象刷新各自的流水线。

多个 [PipelineOwner] 可以组织成一棵树，用于管理多棵渲染树，每个 [PipelineOwner] 负责其中一棵渲染树。要构建或修改这棵树，请调用 [adoptChild] 或 [dropChild]。在上述各个不同的刷新阶段中，[PipelineOwner] 会先在自己所管理的渲染树节点上执行该阶段，然后再对其子节点调用相同的刷新方法。不能对子 [PipelineOwner] 的刷新顺序做任何假设。

[PipelineOwner] 还可以被 [attach]（附加）到某个 [PipelineManifold] 上，这使它能够访问通常由绑定暴露的平台功能，而无需绑定到特定的绑定实现。同一棵树中的所有 [PipelineOwner] 必须附加到同一个 [PipelineManifold] 上。这一过程会在 [adoptChild] 期间自动完成。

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

创建一个流水线拥有者。

通常由绑定（例如 [RendererBinding]）创建，但也可以独立于绑定单独创建，用于通过渲染流水线驱动屏幕外的渲染对象。

## 实例属性

### debugDoingLayout

no setter
此流水线当前是否处于布局阶段。

具体来说，即 [flushLayout] 当前是否正在运行。

仅在启用断言时有效；在 release 构建中始终返回 false。

### debugDoingPaint

no setter
此流水线当前是否处于绘制阶段。

具体来说，即 [flushPaint] 当前是否正在运行。

仅在启用断言时有效。在 release 构建中始终返回 false。

### debugOutstandingSemanticsHandles

no setter
已弃用。

请改用 [SemanticsBinding.debugOutstandingSemanticsHandles]。此 API 存在缺陷，因为某个流水线拥有者上有未完成的语义句柄，并不意味着实际生成了语义信息。

### nodesNeedingLayout

no setter
表示需要在下一次 [flushLayout] 过程中进行布局的重新布局边界的 [RenderObject]。

重新布局边界会在被标记为需要布局时添加进来。[PipelineOwner] 的子类可以利用它们使缓存失效或进行其他性能优化。由于节点可能在任意时刻被标记为需要布局，最好在 [flushLayout] 期间检查它们。

由子 [PipelineOwner] 所拥有的重新布局边界不包含在内。

边界以任意顺序出现，且可能出现多次。

### nodesNeedingPaint

no setter
需要在下一次 [flushPaint] 过程中绘制的 [RenderObject]。

被标记为 [RenderObject.isRepaintBoundary] 的 [RenderObject] 会在被标记为需要绘制时添加进来。[PipelineOwner] 的子类可以利用它们使缓存失效或进行其他性能优化。由于节点可能在任意时刻被标记为需要布局，最好在 [flushPaint] 期间检查它们。

由子 [PipelineOwner] 标记的子节点不包含在内。

### onNeedVisualUpdate

当与此流水线拥有者关联的渲染对象希望更新其视觉外观时调用。

此函数的典型实现会调度一个任务，用于刷新流水线的各个阶段。此函数可能会在短时间内被多次调用，实现时应注意快速丢弃重复调用。

当 [PipelineOwner] 附加到某个 [PipelineManifold] 且提供了 [onNeedVisualUpdate] 时，会调用 [onNeedVisualUpdate] 回调，而不是调用 [PipelineManifold.requestVisualUpdate]。

### onSemanticsOwnerCreated

每当此流水线拥有者创建语义对象时调用。

典型的实现会调度初始语义树的创建。

### onSemanticsOwnerDisposed

每当此流水线拥有者销毁其语义拥有者时调用。

典型的实现会销毁语义树。

### onSemanticsUpdate

每当此流水线拥有者的语义拥有者发出 [SemanticsUpdate] 时调用。

典型的实现会将该 [SemanticsUpdate] 委托给能够处理它的 [FlutterView]。

### rootNode

no setter
此流水线所管理的、没有父节点的唯一对象。

### semanticsOwner

no setter
管理此流水线拥有者语义信息的对象（如果有的话）。

拥有者由 [ensureSemantics] 创建，或者在此拥有者所连接的 [PipelineManifold] 的 [PipelineManifold.semanticsEnabled] 设为 true 时创建。只要 [PipelineManifold.semanticsEnabled] 保持为 true，或者存在通过调用 [ensureSemantics] 产生的未释放 [SemanticsHandle]，该拥有者就一直有效。一旦这两个条件都不再满足，[semanticsOwner] 字段就会恢复为 null。

当 [semanticsOwner] 为 null 时，[PipelineOwner] 会跳过所有与语义相关的步骤。

## 实例方法

### adoptChild

```dart
void adoptChild(PipelineOwner child)
```

将 `child` 添加到此 [PipelineOwner]。

在帧生成的各个阶段中（参见 [RendererBinding.drawFrame]），父 [PipelineOwner] 会先直接完成对其自身所拥有节点的某个阶段处理，然后再对其子 [PipelineOwner] 调用与当前阶段对应的刷新方法。例如，在布局阶段，父 [PipelineOwner] 会先布局自己的节点，然后再对其子节点调用 [flushLayout]。在绘制阶段，它会先绘制自己的节点，然后再对其子节点调用 [flushPaint]。这一顺序同样适用于所有其他阶段。

不能对子 [PipelineOwner] 的刷新顺序做任何假设。

在 [PipelineOwner] 已经开始对其任意子节点调用 [flushLayout] 之后，直到当前帧结束前，都不能再添加新的子节点。

要移除子节点，请调用 [dropChild]。

### attach

```dart
void attach(PipelineManifold manifold)
```

将此 [PipelineOwner] 标记为已附加到给定的 [PipelineManifold]。

通常只会直接在根 [PipelineOwner] 上调用此方法。调用 [adoptChild] 时，子节点会自动附加到其父节点的 [PipelineManifold] 上。

### detach

```dart
void detach()
```

将此 [PipelineOwner] 标记为已分离。

通常只会直接在根 [PipelineOwner] 上调用此方法。调用 [dropChild] 时，子节点会自动从其父节点的 [PipelineManifold] 上分离。

### dispose

```dart
void dispose()
```

释放此流水线拥有者持有的所有资源。

在调用此方法之前，必须先将该流水线拥有者从流水线拥有者树中移除，即它既不能有父节点，也不能有任何子节点（参见 [dropChild]）。它还必须与任何 [PipelineManifold] [detach]（分离）。

调用 dispose 之后，此对象将不再可用。

### dropChild

```dart
void dropChild(PipelineOwner child)
```

移除此前通过 [adoptChild] 添加的子 [PipelineOwner]。

此节点将不再在帧生成期间对 `child` 调用刷新方法。

在 [PipelineOwner] 已经开始对其任意子节点调用 [flushLayout] 之后，直到当前帧结束前，都不能再移除任何子节点。

### ensureSemantics

```dart
SemanticsHandle ensureSemantics({VoidCallback? listener})
```

已弃用。

请改为调用 [SemanticsBinding.ensureSemantics]，并可选地向 [PipelineOwner.semanticsOwner] 添加监听器。此 API 存在缺陷，因为调用它并不能保证实际生成语义信息。

### flushCompositingBits

```dart
void flushCompositingBits()
```

更新 [RenderObject.needsCompositing] 位。

作为渲染流水线的一部分，在 [flushLayout] 之后、[flushPaint] 之前调用。

### flushLayout

```dart
void flushLayout()
```

更新所有脏渲染对象的布局信息。

此函数是渲染流水线的核心阶段之一。布局信息会在绘制之前完成清理，以确保渲染对象在屏幕上显示在最新的位置。

关于此函数用法的示例，请参阅 [RendererBinding]。

### flushPaint

```dart
void flushPaint()
```

更新所有渲染对象的显示列表。

此函数是渲染流水线的核心阶段之一。绘制发生在布局之后、场景重新合成之前，以确保场景在合成时使用每个渲染对象最新的显示列表。

关于此函数用法的示例，请参阅 [RendererBinding]。

### flushSemantics

```dart
void flushSemantics()
```

为被标记为需要更新语义信息的渲染对象更新语义信息。

最初，只有根节点（由 [RenderObject.scheduleInitialSemantics] 调度）需要更新语义信息。

此函数是渲染流水线的核心阶段之一。语义信息在绘制之后编译，且仅在调用过 [RenderObject.scheduleInitialSemantics] 之后才会编译。

关于此函数用法的示例，请参阅 [RendererBinding]。

### requestVisualUpdate

```dart
void requestVisualUpdate()
```

如果 [onNeedVisualUpdate] 非空，则调用它。

用于通知流水线拥有者，与之关联的渲染对象希望更新其视觉外观。

### visitChildren

```dart
void visitChildren(PipelineOwnerVisitor visitor)
```

对此 [PipelineOwner] 的每个直接子节点调用 `visitor`。

另请参阅：

- 用于添加子节点的 [adoptChild]。
- 用于移除子节点的 [dropChild]。
