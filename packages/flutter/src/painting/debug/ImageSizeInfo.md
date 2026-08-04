---
title: ImageSizeInfo
slug: ImageSizeInfo-class
---

Tracks the bytes used by a [dart:ui.Image] compared to the bytes needed to paint that image without scaling it.

## 构造函数

### new

```dart
const ImageSizeInfo({
  String? source,
  required Size displaySize,
  required Size imageSize,
})
```

Creates an object to track the backing size of a [dart:ui.Image] compared to its display size on a [Canvas].

This class is used by the framework when it paints an image to a canvas to report to `dart:developer`'s [postEvent], as well as to the [debugOnPaintImage] callback if it is set.

## 实例属性

### decodedSizeInBytes
no setter
The number of bytes used by the image in memory.

### displaySize
The size of the area the image will be rendered in.

### displaySizeInBytes
no setter
The number of bytes needed to render the image without scaling it.

### imageSize
The size the image has been decoded to.

### source
A unique identifier for this image, for example its asset path or network URL.

## 实例方法

### toJson

```dart
Map<String, Object?> toJson()
```

Returns a JSON encodable representation of this object.

