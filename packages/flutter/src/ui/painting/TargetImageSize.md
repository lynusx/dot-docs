---
title: TargetImageSize
slug: TargetImageSize-class
---

对图像应解码到的尺寸的一种规格说明。

另请参阅：

- [TargetImageSizeCallback]，一个回调，当被 [instantiateImageCodecWithSize] 等图像解码方法查询时，会返回此类的实例。

## 构造函数

### new

```dart
const TargetImageSize({int? width, int? height})
```

创建此类的一个新实例。

`width` 和 `height` 可以都为空，但如果非空，则必须为正数。

## 实例属性

### height

要将图像加载到的高度。

如果此值非空，图像会被解码为指定的高度。如果此值为空且 [width] 也为空，图像会被解码为其固有尺寸。如果此值为空但 [width] 非空，图像会在保持固有宽高比的同时，按照 [width] 值解码出对应的高度。

如果此值非空，则必须为正数。

### width

要将图像加载到的宽度。

如果此值非空，图像会被解码为指定的宽度。如果此值为空且 [height] 也为空，图像会被解码为其固有尺寸。如果此值为空但 [height] 非空，图像会在保持固有宽高比的同时，按照 [height] 值解码出对应的宽度。

如果此值非空，则必须为正数。
