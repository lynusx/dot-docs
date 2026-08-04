---
title: PictureRasterizationException
slug: PictureRasterizationException-class
---

An exception thrown by [Canvas.drawImage] and related methods when drawing an [Image] created via [Picture.toImageSync] that is in an invalid state.

This exception may be thrown if the requested image dimensions exceeded the maximum 2D texture size allowed by the GPU, or if no GPU surface or context was available for rasterization at request time.

## 实例属性

### message
A string containing details about the failure.

### stack
If available, the stack trace at the time [Picture.toImageSync] was called.

