---
title: FilterQuality
slug: FilterQuality-enum
---

用于对图像进行采样的 [ImageFilter]、[Shader] 对象，以及渲染图像的 [Canvas] 操作的质量等级。

放大时，质量通常在 [none] 时最低，在 [low] 和 [medium] 时较高，在缩放系数非常大（超过 10 倍）时以 [high] 质量最高。

缩小时，[medium] 能提供最佳质量，尤其是将图像缩小到不到原尺寸一半，或在这类缩小比例之间做缩放系数动画时。除此之外，[low] 和 [high] 在缩小 50% 到 100% 之间效果相近，但缩小到 50% 以下时图像可能会丢失细节并出现掉帧。

无论放大还是缩小图像，或是在缩放比例未知的情况下，要获得高质量效果，[medium] 通常是一个平衡的好选择。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/filter_quality.png)

另请参阅：

- [Paint.filterQuality]，在 [Canvas] 上调用 drawImage 系列方法时，用于将 [FilterQuality] 传递给引擎。
- [ImageShader]。
- [FragmentShader.setImageSampler]。
- [ImageFilter.matrix]。
- [Canvas.drawImage]。
- [Canvas.drawImageRect]。
- [Canvas.drawImageNine]。
- [Canvas.drawAtlas]。

## 枚举值

### none

最快的过滤方法，但质量也最低。

此取值采用"最近邻"（Nearest Neighbor）算法，在放大或缩小图像时只是简单地重复或去除像素。

### low

质量优于 [none]，速度快于 [medium]。

此取值采用"双线性"（Bilinear）算法，在图像的像素之间进行平滑插值。

### medium

综合表现最好的过滤方法，只有在缩放系数极大时才不如 [high]。

此取值在 [low] 所用"双线性"算法的基础上进行了改进，利用 Mipmap 预先计算图像在一半（以及四分之一、八分之一等）尺寸下的高质量低分辨率版本，再在这些版本之间进行混合，从而在缩小到较小尺寸时防止细节丢失。

{@template dart.ui.filterQuality.seeAlso}
另请参阅：

- [FilterQuality] 类级别的文档，其中详细说明了各个常量值的相对质量。
  {@endtemplate}

### high

在放大系数大于 5 到 10 倍时能达到最佳质量。

缩小图像时，如果缩放比例小于 0.5 倍，或者在对缩放系数做动画时，此选项的效果可能不如 [medium]。

此选项也是速度最慢的。

此取值采用标准的"双三次"（Bicubic）算法，使用三阶方程来平滑像素之间的突变过渡，同时保留一定的边缘感并避免结果中出现尖锐的峰值。

{@macro dart.ui.filterQuality.seeAlso}
