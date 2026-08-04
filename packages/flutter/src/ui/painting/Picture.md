---
title: Picture
slug: Picture-class
---

An object representing a sequence of recorded graphical operations.

To create a [Picture], use a [PictureRecorder].

A [Picture] can be placed in a [Scene] using a [SceneBuilder], via the [SceneBuilder.addPicture] method. A [Picture] can also be drawn into a [Canvas], using the [Canvas.drawPicture] method.

## 静态属性

### onCreate
A callback that is invoked to report a picture creation.

It's preferred to use [MemoryAllocations] in flutter/foundation.dart than to use [onCreate] directly because [MemoryAllocations] allows multiple callbacks.

### onDispose
A callback that is invoked to report the picture disposal.

It's preferred to use [MemoryAllocations] in flutter/foundation.dart than to use [onDispose] directly because [MemoryAllocations] allows multiple callbacks.

## 实例属性

### approximateBytesUsed
no setter
Returns the approximate number of bytes allocated for this object.

The actual size of this picture may be larger, particularly if it contains references to image or other large objects.

### debugDisposed
no setter
Whether this reference to the underlying picture is [dispose]d.

This only returns a valid value if asserts are enabled, and must not be used otherwise.

## 实例方法

### dispose

```dart
void dispose()
```

Release the resources used by this object. The object is no longer usable after this method is called.

### toImage

```dart
Future<Image> toImage(int width, int height)
```

Creates an image from this picture.

The returned image will be `width` pixels wide and `height` pixels high. The picture is rasterized within the 0 (left), 0 (top), `width` (right), `height` (bottom) bounds. Content outside these bounds is clipped.

### toImageSync

```dart
Image toImageSync(
  int width,
  int height, {
  TargetPixelFormat targetFormat = TargetPixelFormat.dontCare,
})
```

Synchronously creates a handle to an image of this picture.

{@template dart.ui.painting.Picture.toImageSync}
The returned image will be [width] pixels wide and [height] pixels high. The picture is rasterized within the 0 (left), 0 (top), [width] (right), [height] (bottom) bounds. Content outside these bounds is clipped.

The image object is created and returned synchronously, but is rasterized asynchronously. If the rasterization fails, an exception will be thrown when the image is drawn to a [Canvas].

If a GPU context is available, this image will be created as GPU resident and not copied back to the host. This means the image will be more efficient to draw.

If no GPU context is available, the image will be rasterized on the CPU.

The [targetFormat] argument specifies the pixel format of the returned [Image]. If [TargetPixelFormat.dontCare] is specified, the pixel format will be chosen automatically based on the GPU capabilities.
{@endtemplate}

