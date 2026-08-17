---
title: PictureRasterizationException
slug: PictureRasterizationException-class
---

当绘制通过 [Picture.toImageSync] 创建、但处于无效状态的 [Image] 时，[Canvas.drawImage] 及相关方法抛出的异常。

如果请求的图像尺寸超过了 GPU 允许的最大二维纹理尺寸，或者在请求栅格化时没有可用的 GPU surface 或 context，就可能抛出此异常。

## 实例属性

### message

一个包含失败详情的字符串。

### stack

如果可用，则为调用 [Picture.toImageSync] 时的调用栈跟踪信息。
