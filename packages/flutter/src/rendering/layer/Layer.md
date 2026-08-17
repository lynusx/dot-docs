---
title: Layer
slug: Layer-class
---

一个组合图层（composited layer）。

在绘制过程中，渲染树会生成一棵组合图层树，这些图层会被上传到引擎并由合成器（compositor）显示。此类是所有组合图层的基类。

大多数图层的属性都可以被修改，图层也可以被移动到不同的父节点下。做出此类更改后，必须显式地重新合成场景；图层树本身并不维护自己的脏状态（dirty state）。

要合成整棵图层树，请使用 [RendererBinding.createSceneBuilder] 创建一个 [ui.SceneBuilder] 对象，将其传给根 [Layer] 对象的 [addToScene] 方法，然后调用 [ui.SceneBuilder.build] 获取一个 [ui.Scene]。之后可以使用 [ui.FlutterView.render] 绘制该 [ui.Scene]。

## 内存

图层会在帧与帧之间保留资源以加快渲染速度。一个图层会一直保留这些资源，直到所有引用该图层的 [LayerHandle] 都将其引用置空。

图层在被释放（dispose）后不得再被使用。如果某个 RenderObject 需要保留一个图层供后续使用，就必须为该图层创建一个句柄（handle）。对于 [RenderObject.layer] 属性，这一过程会自动处理，但额外的图层必须使用自己的 [LayerHandle]。

{@tool snippet}

以下这个 [RenderObject] 是一个重绘边界（repaint boundary），它会推入一个额外的 [ClipRectLayer]。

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
另请参阅：

- [RenderView.compositeFrame]，它实现了在显示器上绘制 [RenderObject] 树的这套重新合成协议。

## 构造函数

### new

```dart
Layer()
```

创建一个 Layer 实例。

## 实例属性

### alwaysNeedsAddToScene

no setter
子类可以将此项重写为 true，以禁用保留渲染（retained rendering）。

### attached

no setter
包含此图层的图层树是否已附加到某个所有者（owner）上。

在调用 [attach] 期间，此值变为 true。

在调用 [detach] 期间，此值变为 false。

### debugCreator

负责创建此图层的对象。

默认值为创建此图层的渲染对象的 [RenderObject.debugCreator] 值。用于调试信息。

### debugDisposed

no setter
如果启用了断言，返回自上次创建任何保留资源以来 [dispose] 是否已被调用。

如果禁用了断言，则抛出异常。

### debugHandleCount

no setter
返回持有此图层的 [LayerHandle] 的对象数量。

如果禁用了断言，此方法会抛出异常。

### debugSubtreeNeedsAddToScene

no setter
此图层或其子树中的任何后代图层是否需要 [addToScene]。

此属性仅用于调试和测试，只有在调用 [updateSubtreeNeedsAddToScene] 之后才有效。

### depth

no setter
此图层在图层树中的深度。

树中节点的深度会随着向下遍历而单调递增，但兄弟节点之间的深度没有任何保证。

深度用于确保节点按深度顺序被处理。

### engineLayer

no setter
存储为此图层创建的引擎图层，以便跨帧复用引擎资源，从而提升应用性能。

此值可以传给 [ui.SceneBuilder.addRetained]，以告知引擎此图层及其所有后代均未发生变化。原生引擎可能借此复用上一帧渲染的纹理；Web 引擎可能借此复用上一帧创建的 HTML DOM 节点。

此值也可以作为 `oldLayer` 参数传给某个 "push" 方法，以告知引擎某图层正在更新一个先前渲染过的图层。Web 引擎可能借此更新先前渲染的 HTML DOM 节点的属性，而不是创建新节点。

### engineLayer

设置用于渲染此图层的引擎图层。

通常此字段会被设为 [addToScene] 的返回值，而该返回值又来自 [ui.SceneBuilder] 某个 "push" 方法（例如 [ui.SceneBuilder.pushOpacity]）产生的引擎图层。

### nextSibling

no setter
此图层在父图层子节点列表中的下一个兄弟节点。

### owner

no setter
此图层的所有者（未附加时为空）。

此图层所属的整棵图层树都共享同一个所有者。

所有者通常是一个 [RenderView]。

### parent

no setter
此图层在图层树中的父节点。

图层树中根节点的 [parent] 为空。

只有 [ContainerLayer] 的子类才能在图层树中拥有子节点。其他所有图层类都只用作图层树中的叶子节点。

### previousSibling

no setter
此图层在父图层子节点列表中的上一个兄弟节点。

### subtreeHasCompositionCallbacks

no setter
以此图层为根的子树中是否有任何合成回调观察者（composition callback observers）。

只有当以此节点为根的子树中存在观察者时，此值才为 true。举例来说，如果父节点有观察者而子节点没有，那么此值在父节点上可能为 true，而在子节点上为 false。

另请参阅：

- [Layer.addCompositionCallback]。

## 实例方法

### addCompositionCallback

```dart
VoidCallback addCompositionCallback(CompositionCallback callback)
```

添加一个回调函数，在此图层所属的图层树被合成时，或者在该图层被分离（detach）且不会再被渲染时触发。

即使某个祖先图层是以保留渲染方式添加的，此回调也会触发，也就是说，即使此图层是通过其某个祖先图层上对 [ui.SceneBuilder.addRetained] 的某次调用被添加到场景中的，此回调依然会触发。

该回调会收到此图层的引用。接收方在回调作用域内不得修改此图层，但可以遍历图层树以获取当前变换或裁剪的相关信息。此时该图层可能已不再处于 [attached] 状态，但即使已分离，它可能仍有一个同样已分离、可供访问的父节点。

如果在 [callback] 内部添加或移除了新的回调，这些新回调会在 _下一次_ 合成事件时开始（或停止）触发。

{@template flutter.rendering.Layer.compositionCallbacks}
合成回调很有用，可以代替推入一个本来只是想观察图层树、而不实际影响合成过程的图层。举例来说，合成回调可用于观察当前容器图层的总变换和裁剪，以判断绘制在其中的渲染对象是否可见。

调用返回的回调函数会将 [callback] 从合成回调列表中移除。
{@endtemplate}

### addToScene

```dart
void addToScene(ui.SceneBuilder builder)
```

重写此方法以将此图层上传到引擎。

### attach

```dart
void attach(covariant Object owner)
```

将此图层标记为已附加到给定的所有者上。

通常只应由 [parent] 的 [attach] 方法调用，也可由 [owner] 用于将树的根节点标记为已附加。

有子节点的子类应重写此方法，在调用继承方法（即 `super.attach(owner)`）之后，将其所有子节点 [attach] 到同一个 [owner] 上。

### debugMarkClean

```dart
void debugMarkClean()
```

将此图层标记为已与引擎同步。

此方法仅用于调试和测试目的，在发布版本构建中此方法不起任何作用。

### describeClipBounds

```dart
Rect? describeClipBounds()
```

描述将应用于此图层内容的裁剪范围（如果有的话）。

### detach

```dart
void detach()
```

将此图层标记为已从其所有者分离。

通常只应由 [parent] 的 [detach] 调用，也可由 [owner] 用于将树的根节点标记为已分离。

有子节点的子类应重写此方法，在调用继承方法（即 `super.detach()`）之后，将其所有子节点都 [detach]。

### dispose

```dart
void dispose()
```

清除此图层持有的所有保留资源。

此方法必须释放诸如 [ui.EngineLayer] 和 [ui.Picture] 之类的资源。调用此方法后，此图层仍然可用，但其持有的任何与图形相关的资源都需要重新创建。

此方法 _仅_ 释放此图层自身的资源。举例来说，如果此图层是一个 [ContainerLayer]，它不会释放任何子节点的资源。不过，调用此方法时，[ContainerLayer] 确实会移除它拥有的所有子节点，如果此图层是某个被移除子节点句柄的最后一个持有者，那么该子节点可能会递归地清理自己的资源。

当所有未处理的 [LayerHandle] 都被释放时，此方法会被自动调用。[LayerHandle] 对象通常由此图层的 [parent] 图层，以及参与创建它的任何 [RenderObject] 持有。

调用此方法后，该对象将不可再用。

### find

```dart
S? find(Offset localPosition)
```

在此图层及其子树中搜索位于 `localPosition` 所描述的点下方、类型为 `S` 的第一个标注。

如果未找到匹配的标注，则返回空。

默认情况下，此方法以 `onlyFirst: true` 调用 [findAnnotations]，并返回结果中的第一个标注。相比重写此方法，更推荐重写 [findAnnotations]，因为在标注搜索过程中，只有 [findAnnotations] 会被递归调用，此方法中的自定义行为会被忽略。

## 关于图层标注

{@macro flutter.rendering.Layer.findAnnotations.aboutAnnotations}

另请参阅：

- [findAllAnnotations]，与此方法类似，但会返回在给定位置找到的所有标注。
- [AnnotatedRegionLayer]，用于在图层树中放置值。

### findAllAnnotations

```dart
AnnotationResult<S> findAllAnnotations(Offset localPosition)
```

在此图层及其子树中搜索位于 `localPosition` 所描述的点下方、类型为 `S` 的所有标注。

如果未找到匹配的标注，则返回一个条目为空的结果。

默认情况下，此方法以 `onlyFirst: false` 调用 [findAnnotations]，并返回其结果中的标注。相比重写此方法，更推荐重写 [findAnnotations]，因为在标注搜索过程中，只有 [findAnnotations] 会被递归调用，此方法中的自定义行为会被忽略。

## 关于图层标注

{@macro flutter.rendering.Layer.findAnnotations.aboutAnnotations}

另请参阅：

- [find]，与此方法类似，但返回在给定位置找到的第一个标注。
- [AnnotatedRegionLayer]，用于在图层树中放置值。

### findAnnotations

```dart
bool findAnnotations(
  AnnotationResult<S> result,
  Offset localPosition, {
  required bool onlyFirst,
})
```

在此图层及其子树中搜索位于 `localPosition` 所描述位置的类型为 `S` 的标注。

此方法由 [find] 和 [findAllAnnotations] 的默认实现调用。重写此方法可以自定义图层应如何搜索标注，或者在图层需要添加自己的标注时使用。

默认实现始终返回 `false`，这意味着此图层及其子节点都没有标注，并且此次标注搜索也不会被吸收（absorbed，说明见下文）。

## 关于图层标注

{@template flutter.rendering.Layer.findAnnotations.aboutAnnotations}
标注（annotation）是一个可选的任意类型对象，可以随图层一起携带。只要拥有该标注的图层包含目标位置且被遍历到，就可以在该位置找到该标注。

搜索标注时，会先递归访问每个子节点，然后才访问此图层本身，因此搜索顺序是从视觉上的前面到后面。标注必须满足给定的限制条件，例如类型和位置。

在此处找到某个值的常见方式，是向图层树中推入一个 [AnnotatedRegionLayer]，或者通过重写 [findAnnotations] 添加所需的标注。
{@endtemplate}

## 参数与返回值

[result] 参数是此方法输出结果标注的位置。在遍历过程中找到的新标注会被添加到末尾。

[onlyFirst] 参数表示：如果为 true，搜索会在找到第一个符合条件的标注后停止；否则会遍历整个子树。

返回值表示此图层及其子树在该位置的不透明度。如果返回 true，则此图层的父节点应跳过位于此图层后方的其他子节点。换句话说，此图层对该类型的标注是不透明的，并已吸收了此次搜索，使得位于其后方的兄弟节点不会感知到此次搜索。如果返回值为 false，则父节点可能会继续搜索其他兄弟节点。

返回值不会影响父节点是否添加自己的标注；换句话说，如果某个图层本应添加一个标注，即使其子节点对该类型标注是不透明的，它仍然总会添加该标注。不过，父节点返回的不透明度可能会受其子节点影响，从而使其所有祖先节点对该类型的标注也变为不透明。

### markNeedsAddToScene

```dart
void markNeedsAddToScene()
```

将此图层标记为已发生变化，需要调用 [addToScene]。

### redepthChildren

```dart
void redepthChildren()
```

调整此节点的子节点（如果有的话）的 [depth]。

有子节点的子类应重写此方法，为每个子节点调用 [ContainerLayer.redepthChild]。不要直接调用此方法。

### remove

```dart
void remove()
```

将此图层从其父图层的子节点列表中移除。

如果此图层的父节点已经为空，则此方法不起任何作用。

### supportsRasterization

```dart
bool supportsRasterization()
```

此图层或其任何子图层是否可以通过 [ui.Scene.toImage] 或 [ui.Scene.toImageSync] 进行栅格化（rasterize）。

如果为 `false`，调用上述方法可能会得到不完整的图像。

在此对象的生命周期内，随着子图层本身被添加或移除，此值可能会发生变化。

### updateSubtreeNeedsAddToScene

```dart
void updateSubtreeNeedsAddToScene()
```

从此图层开始遍历图层子树，判断其是否需要 [addToScene]。

如果满足以下任一条件，则此图层需要 [addToScene]：

- [alwaysNeedsAddToScene] 为 true。
- [markNeedsAddToScene] 已被调用。
- 其任何后代节点需要 [addToScene]。

[ContainerLayer] 重写了此方法，会对其子节点递归调用此方法。
