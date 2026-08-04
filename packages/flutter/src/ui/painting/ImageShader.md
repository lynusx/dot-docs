---
title: ImageShader
slug: ImageShader-class
---

A shader (as used by [Paint.shader]) that tiles an image.

## 构造函数

### new

```dart
ImageShader(
  Image image,
  TileMode tmx,
  TileMode tmy,
  Float64List matrix4, {
  FilterQuality? filterQuality,
})
```

Creates an image-tiling shader.

The first argument specifies the image to render. The [decodeImageFromList] function can be used to decode an image from bytes into the form expected here. (In production code, starting from [instantiateImageCodec] may be preferable.)

The second and third arguments specify the [TileMode] for the x direction and y direction respectively. [TileMode.repeated] can be used for tiling images.

The fourth argument gives the matrix to apply to the effect. The expression `Matrix4.identity().storage` creates a [Float64List] prepopulated with the identity matrix.

All the arguments are required and must not be null, except for [filterQuality]. If [filterQuality] is not specified at construction time it will be deduced from the environment where it is used, such as from [Paint.filterQuality].

