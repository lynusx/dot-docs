---
title: PixelFormat
slug: PixelFormat-enum
---

The format of pixel data given to [decodeImageFromPixels].

## 枚举值

### rgba8888
Each pixel is 32 bits, with the highest 8 bits encoding red, the next 8 bits encoding green, the next 8 bits encoding blue, and the lowest 8 bits encoding alpha. Premultiplied alpha is used.

### bgra8888
Each pixel is 32 bits, with the highest 8 bits encoding blue, the next 8 bits encoding green, the next 8 bits encoding red, and the lowest 8 bits encoding alpha. Premultiplied alpha is used.

### rgbaFloat32
Each pixel is 128 bits, where each color component is a 32 bit float that is normalized across the sRGB gamut.  The first float is the red component, followed by: green, blue and alpha. Premultiplied alpha isn't used, matching [ImageByteFormat.rawExtendedRgba128].

### rFloat32
Each pixel is 32 bits, the red channel is just one 32 bit float.

