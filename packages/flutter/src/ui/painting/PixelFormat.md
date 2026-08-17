---
title: PixelFormat
slug: PixelFormat-enum
---

传给 [decodeImageFromPixels] 的像素数据格式。

## 枚举值

### rgba8888

每个像素占 32 位：最高 8 位编码红色，接下来 8 位编码绿色，再接下来 8 位编码蓝色，最低 8 位编码 alpha。使用预乘 alpha。

### bgra8888

每个像素占 32 位：最高 8 位编码蓝色，接下来 8 位编码绿色，再接下来 8 位编码红色，最低 8 位编码 alpha。使用预乘 alpha。

### rgbaFloat32

每个像素占 128 位，每个颜色分量是一个在 sRGB 色域上归一化的 32 位浮点数。第一个浮点数是红色分量，随后依次是绿色、蓝色和 alpha。不使用预乘 alpha，与 [ImageByteFormat.rawExtendedRgba128] 一致。

### rFloat32

每个像素占 32 位，红色通道就是一个 32 位浮点数。
