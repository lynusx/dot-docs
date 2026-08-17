---
title: debugDisableClipLayers
slug: debugDisableClipLayers-variable
---

设为 true 会导致图层树中的所有裁剪效果被忽略。

可用于调试被裁剪的对象是否在裁剪区域之外进行了过度绘制，也可用于检查过度使用裁剪是否影响了性能。

这不会减少创建的 [Layer] 对象数量，合成策略不受影响；它只是在构建场景时跳过裁剪图层。
