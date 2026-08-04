---
title: OffsetLayer
slug: OffsetLayer-class
---

A layer that is displayed at an offset from its parent layer.

Offset layers are key to efficient repainting because they are created by repaint boundaries in the [RenderObject] tree (see [RenderObject.isRepaintBoundary]). When a render object that is a repaint boundary is asked to paint at given offset in a [PaintingContext], the render object first checks whether it needs to repaint itself. If not, it reuses its existing [OffsetLayer] (and its entire subtree) by mutating its [offset] property, cutting off the paint walk.

## 构造函数

### new

```dart
OffsetLayer({Offset offset = Offset.zero})
```

Creates an offset layer.

By default, [offset] is zero. It must be non-null before the compositing phase of the pipeline.

## 实例属性

### offset
no setter
Offset from parent in the parent's coordinate system.

The scene must be explicitly recomposited after this property is changed (as described at [Layer]).

The [offset] property must be non-null before the compositing phase of the pipeline.

## 实例方法

### toImage

```dart
Future<ui.Image> toImage(Rect bounds, {double pixelRatio = 1.0})
```

Capture an image of the current state of this layer and its children.

The returned [ui.Image] has uncompressed raw RGBA bytes, will be offset by the top-left corner of [bounds], and have dimensions equal to the size of [bounds] multiplied by [pixelRatio].

The [pixelRatio] describes the scale between the logical pixels and the size of the output image. It is independent of the [dart:ui.FlutterView.devicePixelRatio] for the device, so specifying 1.0 (the default) will give you a 1:1 mapping between logical pixels and the output pixels in the image.

This API functions like [toImageSync], except that it only returns after rasterization is complete.

See also:

- [RenderRepaintBoundary.toImage] for a similar API at the render object level.
- [dart:ui.Scene.toImage] for more information about the image returned.

### toImageSync

```dart
ui.Image toImageSync(Rect bounds, {double pixelRatio = 1.0})
```

Capture an image of the current state of this layer and its children.

The returned [ui.Image] has uncompressed raw RGBA bytes, will be offset by the top-left corner of [bounds], and have dimensions equal to the size of [bounds] multiplied by [pixelRatio].

The [pixelRatio] describes the scale between the logical pixels and the size of the output image. It is independent of the [dart:ui.FlutterView.devicePixelRatio] for the device, so specifying 1.0 (the default) will give you a 1:1 mapping between logical pixels and the output pixels in the image.

This API functions like [toImage], except that rasterization begins eagerly on the raster thread and the image is returned before this is completed.

See also:

- [RenderRepaintBoundary.toImage] for a similar API at the render object level.
- [dart:ui.Scene.toImage] for more information about the image returned.

