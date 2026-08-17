---
title: LayerHandle
slug: LayerHandle-class
---

一个句柄（handle），用于防止某个 [Layer] 的平台图形资源被释放。

[Layer] 对象持有诸如 [ui.EngineLayer] 和 [ui.Picture] 之类的原生资源。这些对象可能直接或间接地持有大量纹理内存。

只要还有某个对象可以将某图层添加到场景中，就必须保留该图层的原生资源。通常这个对象要么是该图层的 [Layer.parent]，要么是某个未释放的、会将其追加到某 [ContainerLayer] 的 [RenderObject]。图层会自动持有其子节点的句柄，RenderObject 也会自动持有其 [RenderObject.layer] 的句柄，以及它们通过 [PaintingContext.canvas] 绘制到的任何 [PictureLayer] 的句柄。一旦某图层至少获得过一个句柄，并且所有句柄都已被释放，该图层就会自动释放自己的资源。创建额外图层对象的 [RenderObject] 必须仿照 [RenderObject.layer] 的实现方式，手动管理该图层的句柄。

[RenderObject.layer] 的句柄是自动管理的。

如果某个 [RenderObject] 除了 [RenderObject.layer] 之外还创建了其他图层，并打算与 [RenderObject.layer] 分开复用这些图层，就必须为该图层创建一个句柄，并在不再需要该图层时释放该句柄。举例来说，如果它在 [RenderObject.paint] 中重新创建或将某个现有图层置空，就应释放旧图层的句柄。它还应该在 [RenderObject.dispose] 中释放自己持有的所有图层句柄。

要释放一个图层句柄，将其 [layer] 属性设为空即可。

## 构造函数

### new

```dart
LayerHandle([T? _layer])
```

创建一个新的图层句柄，可以选择性地引用一个 [Layer]。

## 实例属性

### layer

no setter
此对象使其资源保持存活的 [Layer]。

如果没有其他打开的句柄引用同一图层，将此值设为新值或空都会释放先前持有的图层。
