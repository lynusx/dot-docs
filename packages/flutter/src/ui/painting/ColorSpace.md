---
title: ColorSpace
slug: ColorSpace-enum
---

色彩空间描述了某个 [Image] 可用的颜色范围。

此值有助于决定在 [Image.toByteData] 中应使用哪种 [ImageByteFormat]。处于 [extendedSRGB] 色彩空间的图像应使用类似 [ImageByteFormat.rawExtendedRgba128] 的格式，以免丢失超出 sRGB 色域的颜色。

这也是 [Image.colorSpace] 的返回值类型。

另请参阅：https://en.wikipedia.org/wiki/Color_space

## 枚举值

### sRGB

sRGB 色彩空间。

这通常被理解为网页标准的色彩空间，也是非广色域 Flutter 应用所使用的色彩空间。

另请参阅：https://en.wikipedia.org/wiki/SRGB

### extendedSRGB

一种向后兼容 sRGB、但可以用 [0..1] 范围之外的值表示该色域之外颜色的色彩空间。要看到这些扩展值，必须使用类似 [ImageByteFormat.rawExtendedRgba128] 的 [ImageByteFormat]。

### displayP3

Display P3 色彩空间。

这是一种拥有广泛硬件支持的广色域色彩空间，例如在 iOS 上使用 Impeller 时就支持它。在不支持 Display P3 的平台上使用时，颜色会被限制到 sRGB 范围内。

另请参阅：https://en.wikipedia.org/wiki/DCI-P3
