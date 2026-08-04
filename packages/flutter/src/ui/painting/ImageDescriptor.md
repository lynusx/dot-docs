---
title: ImageDescriptor
slug: ImageDescriptor-class
---

A descriptor of data that can be turned into an [Image] via a [Codec].

Use this class to determine the height, width, and byte size of image data before decoding it.

## 构造函数

### raw

```dart
ImageDescriptor.raw(
  ImmutableBuffer buffer, {
  required int width,
  required int height,
  int? rowBytes,
  required PixelFormat pixelFormat,
})
```

Creates an image descriptor from raw image pixels.

The `pixels` parameter is the pixel data. They are packed in bytes in the order described by `pixelFormat`, then grouped in rows, from left to right, then top to bottom.

The `rowBytes` parameter is the number of bytes consumed by each row of pixels in the data buffer. If unspecified, it defaults to `width` multiplied by the number of bytes per pixel in the provided `format`.

## 静态方法

### encoded

```dart
Future<ImageDescriptor> encoded(ImmutableBuffer buffer)
```

Creates an image descriptor from encoded data in a supported format.

## 实例属性

### bytesPerPixel
no setter
The number of bytes per pixel in the image.

On web, this is only supported for [raw] images.

### height
no setter
The height, in pixels, of the image.

On the Web, this is only supported for [raw] images.

### width
no setter
The width, in pixels, of the image.

On the Web, this is only supported for [raw] images.

## 实例方法

### dispose

```dart
void dispose()
```

Release the resources used by this object. The object is no longer usable after this method is called.

This can't be a leaf call because the native function calls Dart API (Dart_SetNativeInstanceField).

### instantiateCodec

```dart
Future<Codec> instantiateCodec({
  int? targetWidth,
  int? targetHeight,
  TargetPixelFormat targetFormat = TargetPixelFormat.dontCare,
})
```

Creates a [Codec] object which is suitable for decoding the data in the buffer to an [Image].

If only one of targetWidth or  targetHeight are specified, the other dimension will be scaled according to the aspect ratio of the supplied dimension.

If either targetWidth or targetHeight is less than or equal to zero, it will be treated as if it is null.

