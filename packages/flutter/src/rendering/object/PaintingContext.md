---
title: PaintingContext
slug: PaintingContext-class
---

用于绘制的场所。

[RenderObject] 不会直接持有画布，而是使用绘制上下文进行绘制。绘制上下文拥有一个 [Canvas]，用于接收各项绘制操作，同时还提供了用于绘制子渲染对象的函数。

在绘制子渲染对象时，绘制上下文所持有的画布可能会发生变化，因为在绘制该子组件前后发出的绘制操作可能会被记录到不同的合成图层中。因此，不要在可能绘制子渲染对象的操作之间持有对该画布的引用。

使用 [PaintingContext.repaintCompositedChild] 和 [pushLayer] 时，会自动创建新的 [PaintingContext] 对象。

## 构造函数

### new

```dart
PaintingContext(ContainerLayer _containerLayer, Rect estimatedBounds)
```

创建一个绘制上下文。

通常仅由 [PaintingContext.repaintCompositedChild] 和 [pushLayer] 调用。

## 静态方法

### debugInstrumentRepaintCompositedChild

```dart
void debugInstrumentRepaintCompositedChild(
  RenderObject child, {
  bool debugAlsoPaintedParent = false,
  required PaintingContext customContext,
})
```

在调试模式下，使用自定义绘制上下文重新绘制给定的渲染对象，该上下文除了执行常规的子组件绘制外，还能记录绘制操作的结果。

另请参阅：

- [repaintCompositedChild]，用于在不进行插桩的情况下重新绘制经过合成的子组件。

### repaintCompositedChild

```dart
void repaintCompositedChild(
  RenderObject child, {
  bool debugAlsoPaintedParent = false,
})
```

重新绘制给定的渲染对象。

该渲染对象必须已附加到某个 [PipelineOwner]，必须拥有一个经过合成的图层，且必须处于需要绘制的状态。该渲染对象的图层（如果有的话）会被复用，其子树中不需要重新绘制的图层也会被复用。

另请参阅：

- [RenderObject.isRepaintBoundary]，用于判断某个 [RenderObject] 是否拥有经过合成的图层。

### updateLayerProperties

```dart
void updateLayerProperties(RenderObject child)
```

更新 [child] 经过合成的图层，但不重新绘制其子组件。

该渲染对象必须已附加到某个 [PipelineOwner]，必须拥有一个经过合成的图层，并且必须处于需要更新合成图层、但不需要绘制的状态。该渲染对象的图层会被复用，其任何子组件都不会被重新绘制，它们的图层也不会被更新。

另请参阅：

- [RenderObject.isRepaintBoundary]，用于判断某个 [RenderObject] 是否拥有经过合成的图层。

## 实例属性

### canvas

override
no setter
用于绘制的画布。

每当使用此上下文绘制子组件时，当前画布都可能发生变化，这意味着持有此获取器返回的画布引用是不稳妥的。

### estimatedBounds

绘制上下文的 [canvas] 记录绘制命令所在范围的估计值。这在调试时可能会有用。

画布允许在这一范围之外进行绘制。

[estimatedBounds] 矩形使用 [canvas] 的坐标系。

### recorder

no setter
此 [PaintingContext] 用于记录与 [Canvas] 交互的记录器。

由于此获取器返回的记录器可能随时发生变化，持有其引用是不稳妥的。

## 实例方法

### addCompositionCallback

```dart
VoidCallback addCompositionCallback(CompositionCallback callback)
```

为此上下文当前使用的 [ContainerLayer] 添加一个 [CompositionCallback]。

每当包含此绘制上下文当前图层的图层树被合成时，或者该图层被分离且不会再被渲染时，都会调用合成回调。无论该图层是否通过保留渲染方式添加，都会发生这种情况。

{@macro flutter.rendering.Layer.compositionCallbacks}

另请参阅：

- [Layer.addCompositionCallback]。

### addLayer

```dart
void addLayer(Layer layer)
```

向记录中添加一个经过合成的叶子图层。

调用此函数后，[canvas] 属性会变为指向一个新的 [Canvas]，该画布会绘制在给定图层之上。

使用此函数的 [RenderObject] 极有可能需要让其 [RenderObject.alwaysNeedsCompositing] 属性返回 true。这会告知祖先渲染对象，此渲染对象将包含一个经过合成的图层，例如，这会导致它们使用经过合成的裁剪。

另请参阅：

- [pushLayer]，用于添加图层并在其中进一步绘制内容。

### appendLayer

```dart
void appendLayer(Layer layer)
```

向记录中添加一个图层，要求记录已经停止。

不要直接调用此函数，请改为调用 [addLayer] 或 [pushLayer]。当添加所有非由 [canvas] 生成的图层时，会在内部调用此函数。

需要自定义图层添加方式的子类应重写此方法。

### createChildContext

```dart
PaintingContext createChildContext(
  ContainerLayer childLayer,
  Rect bounds,
)
```

创建一个配置为向 [childLayer] 绘制的绘制上下文。

`bounds` 是出于调试目的而估计的绘制边界。

### paintChild

```dart
void paintChild(RenderObject child, Offset offset)
```

绘制一个子 [RenderObject]。

如果该子组件拥有自己的合成图层，则会被合成到与此绘制上下文关联的图层子树中。否则，该子组件会被绘制到此上下文当前的 PictureLayer 中。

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

使用路径裁剪后续的绘制内容。

{@macro flutter.rendering.PaintingContext.pushClipRect.needsCompositing}

{@macro flutter.rendering.PaintingContext.pushClipRect.offset}

`bounds` 参数用于指定画布上（以调用方坐标系表示）`painter` 将要绘制的区域。

`clipPath` 参数指定用于裁剪 `painter` 所绘制内容的 [Path]（以调用方坐标系表示）。它不应包含 `offset`。

在应用 `clipPath` 期间会调用 `painter` 回调。它会在调用 [pushClipPath] 期间同步调用。

`clipBehavior` 参数控制路径的裁剪方式。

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

使用圆角矩形裁剪后续的绘制内容。

{@macro flutter.rendering.PaintingContext.pushClipRect.needsCompositing}

{@macro flutter.rendering.PaintingContext.pushClipRect.offset}

`bounds` 参数用于指定画布上（以调用方坐标系表示）`painter` 将要绘制的区域。

`clipRRect` 参数指定用于裁剪 `painter` 所绘制内容的圆角矩形（以调用方坐标系表示）。它不应包含 `offset`。

在应用 `clipRRect` 期间会调用 `painter` 回调。它会在调用 [pushClipRRect] 期间同步调用。

`clipBehavior` 参数控制圆角矩形的裁剪方式。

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

使用圆角超椭圆裁剪后续的绘制内容。

{@macro flutter.rendering.PaintingContext.pushClipRect.needsCompositing}

{@macro flutter.rendering.PaintingContext.pushClipRect.offset}

`bounds` 参数用于指定画布上（以调用方坐标系表示）`painter` 将要绘制的区域。

`clipRSuperellipse` 参数指定用于裁剪 `painter` 所绘制内容的圆角超椭圆（以调用方坐标系表示）。它不应包含 `offset`。

在应用 `clipRSuperellipse` 期间会调用 `painter` 回调。它会在调用 [pushClipRSuperellipse] 期间同步调用。

`clipBehavior` 参数控制圆角矩形的裁剪方式。

命中测试基于 [RSuperellipse] 的外接矩形进行。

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

使用矩形裁剪后续的绘制内容。

{@template flutter.rendering.PaintingContext.pushClipRect.needsCompositing}
`needsCompositing` 参数指定该子组件是否需要合成。通常这与调用方的 [RenderObject.needsCompositing] 值一致。如果为 false，则此方法返回 null，表示不再需要图层。如果调用此方法的渲染对象将 `oldLayer` 存储在其 [RenderObject.layer] 字段中，则应将该字段设为 null。

当 `needsCompositing` 为 false 时，此方法会使用比实际创建图层更高效的方式来应用图层效果。
{@endtemplate}

{@template flutter.rendering.PaintingContext.pushClipRect.offset}
`offset` 参数是从画布坐标系原点到调用方坐标系原点的偏移量。
{@endtemplate}

`clipRect` 是用于裁剪 [painter] 所绘制内容的矩形（以调用方坐标系表示）。它不应包含 `offset`。

在应用 `clipRect` 期间会调用 `painter` 回调。它会在调用 [pushClipRect] 期间同步调用。

`clipBehavior` 参数控制矩形的裁剪方式。

{@template flutter.rendering.PaintingContext.pushClipRect.oldLayer}
对于 `oldLayer` 参数，请指定上一帧创建的图层。这会为引擎提供更多信息以进行性能优化。通常这是渲染对象创建一次后复用于所有后续帧的 [RenderObject.layer] 值，直到不再需要该图层（例如渲染对象不再需要合成）或渲染对象改变了图层的类型（例如从透明度图层变为裁剪矩形图层）为止。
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

使用颜色滤镜混合后续的绘制内容。

{@macro flutter.rendering.PaintingContext.pushLayer.offset}

`colorFilter` 参数是混合 `painter` 所绘制内容时使用的 [ColorFilter] 值。

在应用 `colorFilter` 期间会调用 `painter` 回调。它会在调用 [pushColorFilter] 期间同步调用。

{@macro flutter.rendering.PaintingContext.pushClipRect.oldLayer}

使用此函数的 [RenderObject] 极有可能需要让其 [RenderObject.alwaysNeedsCompositing] 属性返回 true。这会告知祖先渲染对象，此渲染对象将包含一个经过合成的图层，例如，这会导致它们使用经过合成的裁剪。

### pushLayer

```dart
void pushLayer(
  ContainerLayer childLayer,
  PaintingContextCallback painter,
  Offset offset, {
  Rect? childPaintBounds,
})
```

将给定的图层追加到记录中，并使用该图层调用 `painter` 回调，同时将 `childPaintBounds` 作为该子组件估计的绘制边界传入。`childPaintBounds` 可用于调试，但不会影响实际绘制。

给定的图层必须是一个未附加的孤立图层。（提供一个新创建的对象，而不是复用已有图层，即可满足这一要求。）

{@template flutter.rendering.PaintingContext.pushLayer.offset}
`offset` 是传给 `painter` 的偏移量。需要特别说明的是，它并不是应用到图层本身的偏移量。从概念上讲，图层默认没有位置或尺寸，尽管它们可以对其内容进行变换。例如，[OffsetLayer] 会对其子组件应用偏移量。
{@endtemplate}

如果未指定 `childPaintBounds`，则使用当前图层的绘制边界。如果子图层不对其内容应用任何变换或裁剪，这种做法是合适的。如果指定了 `childPaintBounds`，则必须使用新图层的坐标系（即其子组件在应用了任何内容变换之后所看到的坐标系），并且不应超出当前图层的绘制边界。

另请参阅：

- [addLayer]，用于推送一个图层而不在其中进一步绘制内容。

### pushOpacity

```dart
OpacityLayer pushOpacity(
  Offset offset,
  int alpha,
  PaintingContextCallback painter, {
  OpacityLayer? oldLayer,
})
```

使用 alpha 值混合后续的绘制内容。

`offset` 参数表示要应用到所有子组件（即 `painter` 创建的渲染内容）的偏移量。

`alpha` 参数是混合 `painter` 所绘制内容时使用的 alpha 值。alpha 值为 0 表示绘制内容完全透明，为 255 表示完全不透明。

在应用 `alpha` 期间会调用 `painter` 回调。它会在调用 [pushOpacity] 期间同步调用。

{@macro flutter.rendering.PaintingContext.pushClipRect.oldLayer}

使用此函数的 [RenderObject] 极有可能需要让其 [RenderObject.alwaysNeedsCompositing] 属性返回 true。这会告知祖先渲染对象，此渲染对象将包含一个经过合成的图层，例如，这会导致它们使用经过合成的裁剪。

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

使用矩阵变换后续的绘制内容。

{@macro flutter.rendering.PaintingContext.pushClipRect.needsCompositing}

`offset` 参数是传给 `painter` 的偏移量，也是 `transform` 所使用原点的偏移量。

`transform` 参数是调用 `painter` 期间用于变换坐标系的 [Matrix4]。它不应包含 `offset`。它实际上是在应用 `offset` 之后再应用的。

在应用 `transform` 期间会调用 `painter` 回调。它会在调用 [pushTransform] 期间同步调用。

{@macro flutter.rendering.PaintingContext.pushClipRect.oldLayer}

### setIsComplexHint

```dart
void setIsComplexHint()
```

提示当前图层中的绘制内容较为复杂，适合进行缓存。

如果未设置此提示，合成器会应用自己的启发式规则来判断当前图层是否复杂到值得缓存。

调用此方法可确保有可用的 [Canvas]。只有当前画布上的绘制调用会得到此提示；当向绘制上下文添加新图层后（例如通过 [addLayer] 或 [pushLayer]）所创建的新画布，不会继承此提示。

### setWillChangeHint

```dart
void setWillChangeHint()
```

提示当前图层中的绘制内容在下一帧很可能会发生变化。

此提示会告知合成器不要缓存当前图层，因为该缓存今后不会被使用。如果未设置此提示，合成器会应用自己的启发式规则来判断当前图层今后是否可能被复用。

调用此方法可确保有可用的 [Canvas]。只有当前画布上的绘制调用会得到此提示；当向绘制上下文添加新图层后（例如通过 [addLayer] 或 [pushLayer]）所创建的新画布，不会继承此提示。

### stopRecordingIfNeeded

```dart
void stopRecordingIfNeeded()
```

如果录制已经开始，则停止向画布录制。

不要直接调用此函数：此类中的其他函数会在需要时调用此方法。在添加图层或最终确定某次绘制的结果之前，会在内部调用此函数以确保录制已停止。

需要自定义画布录制方式的子类应重写此方法，以保存自定义画布录制的结果。
