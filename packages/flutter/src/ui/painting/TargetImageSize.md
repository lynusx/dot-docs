---
title: TargetImageSize
slug: TargetImageSize-class
---

A specification of the size to which an image should be decoded.

See also:

- [TargetImageSizeCallback], a callback that returns instances of this class when consulted by image decoding methods such as [instantiateImageCodecWithSize].

## 构造函数

### new

```dart
const TargetImageSize({int? width, int? height})
```

Creates a new instance of this class.

The `width` and `height` may both be null, but if they're non-null, they must be positive.

## 实例属性

### height
The height into which to load the image.

If this is non-null, the image will be decoded into the specified height. If this is null and [width] is also null, the image will be decoded into its intrinsic size. If this is null and [width] is non-null, the image will be decoded into a height that maintains its intrinsic aspect ratio while respecting the [width] value.

If this value is non-null, it must be positive.

### width
The width into which to load the image.

If this is non-null, the image will be decoded into the specified width. If this is null and [height] is also null, the image will be decoded into its intrinsic size. If this is null and [height] is non-null, the image will be decoded into a width that maintains its intrinsic aspect ratio while respecting the [height] value.

If this value is non-null, it must be positive.

