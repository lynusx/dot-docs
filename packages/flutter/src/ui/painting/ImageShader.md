---
title: ImageShader
slug: ImageShader-class
---

一种平铺图像的着色器（由 [Paint.shader] 使用）。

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

创建一个图像平铺着色器。

第一个参数指定要渲染的图像。可以使用 [decodeImageFromList] 函数从字节数据解码出这里所需形式的图像（在生产代码中，从 [instantiateImageCodec] 开始可能更好）。

第二个和第三个参数分别指定 x 方向和 y 方向的 [TileMode]，可用 [TileMode.repeated] 来平铺图像。

第四个参数给出应用于该效果的矩阵。表达式 `Matrix4.identity().storage` 会创建一个预先填充了单位矩阵的 [Float64List]。

除 [filterQuality] 外，所有参数都是必需的，不能为空。如果构造时未指定 [filterQuality]，会根据其使用环境（例如 [Paint.filterQuality]）推断得出。
